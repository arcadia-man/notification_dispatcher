# notification-dispatcher

![CI](https://github.com/arcadia-man/notification_dispatcher/actions/workflows/ci.yml/badge.svg) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A rule-driven notification system built in TypeScript. Events enter through a handler, pass through a rules engine, and are dispatched to the right channels — email, SMS, or Slack — with batch processing, exponential backoff retries, quiet-hour scheduling, and per-channel delivery metrics.

## Why This Exists

Production notification systems have to solve several problems at once: different channels have different delivery windows, transient failures need retries without hammering the downstream service, and not every event should trigger every channel for every user. This service wires those pieces together in a clean, testable architecture where each concern is isolated — the rules engine decides *whether* to send, the dispatcher decides *when* and *how many times*, and the metric tracker tells you what happened.

## Tech Stack

TypeScript · Node.js 20 · Jest · json-rules-engine

## Features

- **Batch processing** — events are queued and flushed at a configurable interval rather than sent inline
- **Exponential backoff retries** — 3 attempts by default, backoff doubles on each failure (1s → 2s → 4s)
- **Quiet hours and business hours scheduling** — messages that arrive outside the allowed window stay in the queue until the window opens
- **Rules engine** — dynamic per-event rules (e.g. notify only during business hours, notify only if order amount > $100)
- **Channel-specific formatting** — email, SMS and Slack each format the message differently
- **Delivery metrics** — events received, notifications sent per channel, failures, retries, and permanent failures tracked and printed after each batch

## Getting Started

### Prerequisites

Node.js 20

### Setup

```bash
git clone https://github.com/arcadia-man/notification_dispatcher.git
cd notification_dispatcher
npm install
```

### Run

```bash
npm run dev        # ts-node, no build step
npm run start      # build then run
```

### Test

```bash
npm test
```

## Project Structure

```
notification_dispatcher/
├── src/
│   ├── channels/           # Email, SMS, Slack channel implementations
│   ├── constants/          # Channel enum, EventType, ChannelTriggerTime
│   ├── interfaces/         # Event, User, Contact, Preferences, Order, Ad
│   ├── lib/
│   │   ├── NotificationDispatcher.ts   # Batch queue, retry, backoff
│   │   └── RulesEngine.ts              # json-rules-engine wrapper
│   ├── services/
│   │   ├── EventHandlerService.ts      # Entry point — receives events
│   │   ├── RuleEngineService.ts        # Evaluates rules per event
│   │   ├── UserService.ts              # User preferences lookup
│   │   └── MetricTracker.ts            # Delivery stats
│   ├── utils/
│   │   ├── timeUtils.ts                # shouldSendNow — quiet/business hours
│   │   └── userDtl.ts                  # User detail helpers
│   └── index.ts                        # Simulation entry point
└── tests/
    ├── dispatcher.test.ts              # NotificationDispatcher unit tests
    └── eventHandler.test.ts            # EventHandlerService unit tests
```

## How It Works

```
Event
  → EventHandlerService
      → RuleEngineService (should this user get this notification?)
          → NotificationDispatcher.dispatch() (queues with trigger time)
              → processBatch() runs every batchIntervalMs
                  → shouldSendNow() checks quiet/business hours
                      → sendWithRetry() → Channel.send()
                          → MetricTracker.display()
```

Each channel implements the `NotificationChannel` interface with a single `send(userId, message): Promise<boolean>` method. Adding a new channel (WhatsApp, push) means implementing that interface and registering it — nothing else changes.

## Metrics Output

After each batch cycle the tracker prints:

```
----- Notification Metrics -----
Total Events Received: 5
Notifications Sent (by Channel):
  - email: 2
  - slack: 1
  - sms: 1
Total Failures: 2
Total Retries: 3
Total Success: 4
Permanent Failures: -1
--------------------------------
```

## Design Decisions and Trade-offs

**In-process queue vs external broker** — the message queue is in-memory. This keeps the system self-contained and easy to run, but messages are lost if the process restarts. In production you would back the queue with Redis, Kafka, or SQS — the dispatcher interface is designed so the queue implementation can be swapped without touching the retry or channel logic.

**Synchronous batch loop vs event loop** — `setInterval` drives the batch. This is straightforward but means the interval fires even when the queue is empty. A condition variable or a Redis-backed blocking pop would be more efficient at scale.

**Rules engine** — `json-rules-engine` lets rules be expressed as plain JSON, which means they can be loaded from a database or config file at runtime without a code deploy.

## Roadmap

- Persistent queue backed by Redis or Kafka
- Push notification and WhatsApp channels
- Event and metric storage in a database
- Admin dashboard for rule management and delivery monitoring
