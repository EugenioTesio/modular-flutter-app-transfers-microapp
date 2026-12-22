# Transfers Micro App Constitution

The **local** constitution of the Transfers micro app, which moves the user's money. It adds to the [global constitution](https://github.com/EugenioTesio/modular-flutter-app-container/blob/main/.specify/memory/constitution.md) (`.specify/memory/constitution.md` in the container repository), and never relaxes it.

**Extends**: global constitution 1.x

Transfers has no code and no specification yet. Most rules apply what the approved specifications decided to Transfers' role. The ones marked **Proposed** were drafted with this file, and no specification covers them yet. Merging this file accepts them.

## Core Principles

### I. Account Data Comes From Its Owner

- Transfers MUST get accounts and balances through the endpoints and screens that Accounts publishes, and MUST NOT call the Accounts backend or keep its own copy of the data.
- Each answer is read with a check of its shape. An answer that doesn't match is handled as an exception, never with a cast that can throw.
- Transfers MUST handle each outcome: the data, 400 with each documented error code (`unauthenticated` and `forbidden` included), 404, 500, and a cancelled account picker.
- In a build without Accounts, Transfers explains what isn't available, and MUST NOT crash.

```mermaid
sequenceDiagram
    actor User
    participant Transfers
    participant Accounts
    User->>Transfers: Start a transfer
    Transfers->>Accounts: Open the account picker
    alt Account chosen
        Accounts-->>Transfers: Result map with the account id
        Transfers->>Accounts: Request the balance
        Accounts-->>Transfers: Balance, or an exception
        Transfers-->>User: Amount step, or what went wrong
    else Dismissed
        Accounts-->>Transfers: Cancelled
        Transfers-->>User: Stay where they were
    end
```

### II. No Transfer Happens Twice

**Proposed.**

- A transfer that may have reached the backend MUST NOT be sent again unless the backend can recognize the repetition.
- The confirm action MUST be ignored while a transfer is being sent.
- A `timeout` or a lost connection means the result is unknown. The user is told so, and MUST NOT be told that the transfer was rejected.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Confirming: details complete
    Confirming --> Draft: edit
    Confirming --> Sending: confirmed once
    Sending --> Accepted: backend accepts
    Sending --> Rejected: backend rejects
    Sending --> Unknown: timeout or connection lost
    Unknown --> Accepted: backend says it exists
    Unknown --> Draft: backend says it doesn't
    Rejected --> Draft: correct and try again
    Accepted --> [*]
```

**Rationale**: Core's API client doesn't repeat a call by itself. The one exception is the retry after a `401`, a call the backend refused before doing anything. What happens after any other exception is Transfers' decision.

### III. The User Confirms What Will Happen

**Proposed.**

- Before sending, the user MUST see the source account, the recipient, the amount with its currency, and any fee.
- What is sent MUST be exactly what was shown. A change to any of those values needs a new confirmation.
- A deep link or a message from another micro app can fill in a draft. It MUST NOT confirm or send a transfer.

### IV. The Backend Decides

**Proposed.**

- The checks on the device help the user. The backend's answer is the only one that counts, including for limits and available balance.
- An amount MUST be an integer in the currency's smallest unit, together with its currency. Floating-point numbers are not allowed.

### V. Transfer Data Is Personal Data

- Amounts, recipients, account numbers, and references the user typed MUST NOT appear in a log, an analytics event, a crash report, or an exception's message.
- A draft is kept only under Transfers' own declared keys.
- **Proposed**: a draft MUST be removed when it is sent, when the user discards it, and when the session ends.

### VI. Prove It Without Accounts

- The example and the tests MUST run with stub endpoints in place of Accounts, one for each documented outcome.
- Each state in the diagram of principle II MUST have a test, the unknown result included.

## Local Constraints

- The id is `transfers`, and routes start with `/transfers`.
- **Proposed**: every route needs a signed-in user.

## Open Decisions

These are undecided on purpose. Transfers' first specification settles them, and this file is amended with the result:

1. How the backend recognizes a repeated transfer, and how the app asks for the state of an unknown one.
2. The types of transfer, their limits, and whether some need a second factor.
3. Whether drafts are kept between sessions. Until this is decided, principle V removes them.
4. What Transfers publishes for other micro apps.

## Governance

The global constitution's rules on precedence, amendments, versioning, and compliance apply. A change to this file goes through a pull request in this repository.

**Version**: 1.0.0 | **Ratified**: 2026-12-22 | **Last Amended**: 2026-12-22
