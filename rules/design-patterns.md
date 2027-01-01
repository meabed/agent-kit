---
description: Put logic where it belongs, check untrusted data once, and make repeated writes safe. Use when designing or changing services, APIs, jobs, integrations, or data models.
---

# Design patterns

## Boundaries

- Each module has one responsibility. Put logic in the module that owns it, and do not check again
  what another service already decides.
- Move slow work out of the request into a job that is safe to run twice.
- Logic reads the shape of the data, never the name of one customer, provider, or record. A new one
  is a new record or catalog entry, not a new `if`.
- Hosts, limits, and keys come from configuration. Local defaults work without setup. A missing
  production secret stops the start with a clear message.

## Untrusted input

- Check input once, where it enters, with a schema. An invalid request gets a clear error. Code after
  that point trusts the type.
- Treat other outside data the same way: API responses, webhooks, old database records, and model
  output can be missing, partial, or changed. Keep what is usable, give the rest a default, and log
  what was dropped.
- Never give a default to identity, permissions, or money. Fail with a clear error.

## Writes that can repeat

- Assume that every request and job can run twice. Choose one way to make that safe:
  - set the final state, such as `status: 'paused'`, instead of toggling it;
  - let the latest request win, with its ID in the write condition;
  - join the run that is already in progress;
  - use a key for work that must happen once, such as a payment or an email.
- Make the check and the write one atomic operation. When a conditional write matches nothing, skip
  its side effects.

## Interfaces

- Design every state: loading, empty, error, keyboard focus, narrow screen, and dark mode. Content
  does not jump while it loads.
- Put a record's ID in the URL path. Use query parameters for the state of the view.
- An error for a user says what happened and what to do next. Keep stack traces, internal codes, and
  request URLs out of it.
- A command-line tool prints a clear result for success and failure, with the next step.
