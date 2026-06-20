# Async Queue Architecture

Architecture writeup for the background job system I built at Advergrow 
Solutions: a BullMQ-based async processing backbone handling ad 
publishing, payments, subscriptions, affiliate payouts, and automated 
AI workflows across two products.

No proprietary source code. This documents the design and the reasoning 
behind it.

---

## Context

The platform needed reliable handling of work that couldn't block an 
HTTP response: publishing ads to Meta and Google, processing payment 
webhooks, running scheduled AI report workflows, and archiving data. 
The queue system is the backbone for all of it.

---

## Core structure

One queue per job type, one dedicated worker per queue. No shared 
generic job queue. The pattern repeats across 24+ pairs: a producer 
class that exposes an addJob() method, a consumer class that starts 
processing at boot, and a constants file that owns the queue name, 
Redis prefix, and job name strings.

BullMQ is used directly rather than through the @nestjs/bullmq wrapper. 
This keeps direct access to newer BullMQ APIs (upsertJobScheduler, 
fine-grained retry and retention options) that the wrapper abstracts 
away, and makes imperative boot-time registration straightforward.

Every queue prefix uses Redis Cluster hash-tag notation, forcing all 
of a queue's keys onto the same hash slot. This is required for 
BullMQ's multi-key Lua scripts to stay atomic on a clustered Redis. 
It works silently without hash tags on a single node and breaks on a 
cluster — easy to get wrong and hard to catch until it matters.

---

## Dispatch

Domain services enqueue after handling a request. Webhook controllers 
drop the raw event onto a queue and return 200 immediately. Workers 
enqueue onto other queues when one job's result triggers another. 
Cross-queue chaining is common, particularly in the affiliate and 
workflow paths.

Destructive scheduled jobs are gated by a two-factor environment check 
at boot. If the check fails, the scheduler is torn down rather than 
left registered — making it structurally impossible for a non-production 
environment to run destructive work against production data even with 
production-shaped config.

---

## What made this hard

**Exactly-once semantics on a retrying queue.** The workflow execution 
path needed three independent layers: advance the next-run timestamp 
before dispatching (so a scheduler retry doesn't double-dispatch), a 
deterministic job ID keyed to the workflow and time slot (so two 
concurrent ticks collapse onto the same job), and a database-unique 
idempotency key for credit deduction (so a job retry doesn't 
double-charge). No single layer is sufficient alone.

**Lock races between concurrent dispatches.** The workflow run uses 
an atomic conditional update — claim the lock only if it's free or 
stale, proceed only if exactly one row changed. The naive read-then-set 
pattern looks correct and races. This was a fix for a prior double-run 
bug.

**Distinguishing a dead worker from a slow one.** A heartbeat bumps a 
running-at timestamp on an interval. The stale threshold is sized at 
twice the maximum expected run duration plus the heartbeat interval, so 
a legitimately slow AI generation is never reclaimed mid-flight while a 
crashed worker is reclaimed after the threshold passes.

---

## What I'd do differently now

**Centralize job options.** Retry attempts, backoff, and retention are 
set per add() call today and inconsistent across queues. Some queues 
have no retry configured at all. A shared defaultJobOptions on the 
Queue constructor would make that an explicit choice rather than an 
omission.

**Separate worker runtime from the API server.** Workers start 
in-process today, sharing runtime with request handling and unable to 
scale independently. A dedicated worker process would isolate them.

**Normalize scheduling timezones.** Crons across the system mix an 
explicit timezone, UTC, and server-local. For jobs with business logic 
tied to a specific timezone, the cron timezone and the processing logic 
must be kept in sync manually. One canonical scheduling timezone removes 
that class of errors.
