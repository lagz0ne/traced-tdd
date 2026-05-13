# Golden Example: Registration Flow

A worked example of Traced TDD on a five-layer stack. No code. Just diagrams, tables, and test placement.

Stack: `config` → `db_connection` → `mail_service` → `user_service` → `registration_service`.

**The diagnostic property in one line:** when a production request fails at the top boundary, the error type returned names the owning layer. The trace is the type.

## 1. Layer graph

```
                    ┌──────────────────────────┐
                    │   registration_service   │   ← top boundary
                    └──────────────────────────┘
                          │              │
                          ▼              ▼
              ┌──────────────────┐  ┌──────────────────┐
              │   user_service   │  │   mail_service   │
              └──────────────────┘  └──────────────────┘
                          │              │
                          ▼              ▼
              ┌──────────────────┐       │
              │  db_connection   │       │
              └──────────────────┘       │
                          │              │
                          ▼              ▼
                    ┌──────────────────────────┐
                    │          config          │   ← bottom (no deps)
                    └──────────────────────────┘
```

Edges = "consumes from". Tests follow the same shape.

## 2. Declared error sets

Each layer declares its error contract. Origin tag in brackets — this is the trace.

### config
```
ConfigFileNotFound       [own]
ConfigParseError         [own]
ConfigMissingKey         [own]
```

### db_connection
```
ConfigMissingKey         [from config]   ← consumed
ConnectionFailed         [own]
QueryFailed              [own]
Critical                 [own]           ← wraps unknowns, carries origin
```

### mail_service
```
ConfigMissingKey         [from config]
SmtpConnectFailed        [own]
SmtpAuthFailed           [own]
MailRejected             [own]
Critical                 [own]
```

### user_service
```
UserNotFound             [own]
UserAlreadyExists        [own]
UserPersistenceFailed    [own]           ← transformed from db_connection
Critical                 [own]
```

### registration_service
```
RegistrationFailed       [own]           ← transformed
DuplicateRegistration    [own]           ← transformed from user_service
Critical                 [own]
```

Notice: `ConnectionFailed` and `QueryFailed` do **not** appear in `user_service`'s declared set. They were Transformed into `UserPersistenceFailed`. The trace shape changed at the boundary — and that's the point. Above the user_service layer, no one needs to know whether persistence failed at the socket or the query level. That distinction is meaningful at db, not at user.

## 3. Acknowledgment tables

For each layer, every consumed error gets one decision: Resolve, Transform, or Propagate.

### db_connection acknowledges errors from config

| Consumed error      | Decision  | Becomes                              |
|---------------------|-----------|--------------------------------------|
| ConfigFileNotFound  | Propagate | (passes through unchanged)           |
| ConfigParseError    | Propagate | (passes through unchanged)           |
| ConfigMissingKey    | Propagate | (passes through unchanged)           |

db_connection cannot recover from config errors. It propagates. In practice the contract lists everything callers can see, including these propagated ones.

### mail_service acknowledges errors from config

Same shape — propagates all three.

### user_service acknowledges errors from db_connection

| Consumed error          | Decision  | Becomes                              |
|-------------------------|-----------|--------------------------------------|
| ConnectionFailed        | Transform | UserPersistenceFailed                |
| QueryFailed             | Transform | UserPersistenceFailed                |
| Critical (from db)      | Transform | Critical (user_service's own)        |
| ConfigFileNotFound      | Propagate | (a config problem is a config problem at every layer) |
| ConfigParseError        | Propagate |                                      |
| ConfigMissingKey        | Propagate |                                      |

`user_service` collapses db errors into one user-domain error. Resolve doesn't happen here because user_service can't recover — it can only relabel. The trace is preserved in the Critical payload.

### registration_service acknowledges errors from below

| Consumed error             | Decision  | Becomes                              |
|----------------------------|-----------|--------------------------------------|
| UserAlreadyExists          | Transform | DuplicateRegistration                |
| UserNotFound               | Resolve   | (impossible during registration — log + treat as bug) |
| UserPersistenceFailed      | Transform | RegistrationFailed                   |
| SmtpConnectFailed          | **Resolve** | (registration succeeds; mail retried async) |
| SmtpAuthFailed             | **Resolve** | (registration succeeds; ops alerted)       |
| MailRejected               | **Resolve** | (registration succeeds; logged)            |
| Critical (any)             | Propagate | Critical                             |
| Config errors              | Propagate |                                      |

Three Resolves on mail errors. This is the **architectural decision** that registration doesn't fail when mail fails. The decision lives in code as three explicit branches, each one a Resolve.

The mail errors **stop here**. They don't appear in `registration_service`'s declared set. The trace terminates.

## 4. Test placement

One test per acknowledged error, in its owning layer.

### config tests
```
test: ConfigFileNotFound when path does not exist
test: ConfigParseError on malformed file
test: ConfigMissingKey when required key absent
```

### db_connection tests
```
test: ConnectionFailed on bad host
test: QueryFailed on syntax error
test: Critical wraps an unexpected exception type
test: ConfigMissingKey propagates unchanged from config
```

### mail_service tests
```
test: SmtpConnectFailed when SMTP host unreachable
test: SmtpAuthFailed when credentials wrong
test: MailRejected when recipient rejected
test: Critical wraps unexpected exception
```

### user_service tests
```
test: UserNotFound when lookup misses
test: UserAlreadyExists on duplicate insert
test: ConnectionFailed from db becomes UserPersistenceFailed
test: QueryFailed from db becomes UserPersistenceFailed
test: Critical from db becomes user_service Critical
```

What's **not** here: no test in user_service checks db's *internal* behavior. The transform tests trust that db_connection produces ConnectionFailed correctly (already tested at db layer) and only verify the **transformation**.

### registration_service tests
```
test: happy path — user created, mail sent
test: UserAlreadyExists from user_service becomes DuplicateRegistration
test: UserPersistenceFailed from user_service becomes RegistrationFailed
test: SmtpConnectFailed — registration STILL succeeds
test: SmtpAuthFailed — registration STILL succeeds
test: MailRejected — registration STILL succeeds
test: Critical from any layer propagates as Critical
```

The three "mail fails but registration succeeds" tests are the **most important tests in the suite**. They lock in the architectural decision that mail is non-blocking. Without them, a future developer "fixing" mail handling could silently break the contract.

## 5. Ripple diagram

What happens when `db_connection` adds a new declared error, say `ConnectionPoolExhausted`?

```
Step 1: db_connection adds ConnectionPoolExhausted to its declared set.
        New test at db_connection layer.

Step 2: user_service must decide on ConnectionPoolExhausted.
        Picks: Transform → UserPersistenceFailed.
        New test at user_service: ConnectionPoolExhausted → UserPersistenceFailed.

Step 3: registration_service?
        registration's contract receives UserPersistenceFailed.
        That shape did NOT change.
        registration_service has nothing to update.

        ▶ Ripple stops at user_service.
```

If user_service had Propagated instead, registration would also need a decision, and likely the public API too. The Transform decision at user_service bounds the cost.

## 6. Critical trace walkthrough

A wild `NullPointerException` (or equivalent) leaks from a third-party library inside `db_connection`.

```
db_connection's boundary catch:
    catch (anything not in declared set):
        wrap → Critical(origin: "db_connection", cause: <details>)
        propagate

user_service consumes:
    sees: Critical (from db, origin tag preserved)
    decision: Transform → Critical (own, chains origin)
    payload now: Critical(origin: "user_service ← db_connection", ...)

registration_service consumes:
    sees: Critical
    decision: Propagate → caller sees full chain

Top boundary (HTTP handler, CLI, etc.):
    sees: Critical(origin: "user_service ← db_connection", cause: ...)
    decision: Resolve → return 500, log full chain, alert ops
```

The unknown was labeled at the first boundary it crossed. It became `Critical` and traveled the contract chain as a first-class declared error. **The origin tag accumulates as the Critical propagates** — so when ops sees the 500, the error payload tells them exactly which layer first saw the unknown. Attribution by construction.

## 7. What this buys you

- **Attribution by type.** Top boundary returns `Critical(origin: db_connection, cause: NPE)`. The diagnostic is in the type, not in log archaeology.
- **Refactor cost.** Changing user_service's *implementation* breaks only user_service's tests. Changing user_service's *declared set* breaks only the layers that consumed the change.
- **No mock sprawl.** registration's tests use a stub user_service that returns user_service's declared errors. Not a mock of user_service's methods or its db calls.
- **No coverage theatre.** Coverage is exhaustiveness over the declared set, not line coverage. Either every declared error has a test, or it doesn't. Binary.

## 8. Where to draw your own diagram

When applying this skill to a real project, produce these artifacts before writing any test:

1. The layer graph (section 1 style).
2. The declared error set per layer (section 2 style).
3. The acknowledgment table per layer (section 3 style).
4. The test list per layer (section 4 style).

Then write the tests. In that order. The discipline is in the planning. The code falls out.
