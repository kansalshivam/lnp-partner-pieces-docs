# 06. Flows

**Host:** LnP's admin console and the `sandbox` service of the DIGIT sandbox. This part is the `assistant` module with its panel and pages. Every flow
needs `ASSISTANT_ENABLED=true`; with it off, none exists. All **In an open PR**.

## Flow 1. An admin asks a question

**Services it touches:** admin console, sandbox plugin, `sandbox` (assistant module), LnP's Keycloak, LnP APIs, the AI model API, Postgres.

1. The admin presses **Help**, then **Ask the assistant**, and types a question.
2. The panel gets the admin's token from the console (`getToken`) and sends `POST /sandbox/assistant/v1/chats/{id}/messages`.
3. The module checks the token against the account's realm and the admin roles.
4. It applies the per-minute limit, checks the chat belongs to this admin, and takes the chat's lock.
5. A rude or explicit message gets a fixed warning here and stops (nothing sent to the model).
6. Personal details are masked; application numbers become `ref-n`; the question row starts.
7. If the account's daily limit is reached, a fixed reply ends it.
8. The model gets the rules, the knowledge base, the chat and the question; it may call look-ups.
9. Each look-up reads LnP with the admin's token; only allow-listed fields go back to the model.
10. The answer streams to the panel; sentences with unread figures are replaced; **Open** links come from the live menu.
11. The answer, outcome, labels, look-ups, model, knowledge version and tokens are stored.

```mermaid
sequenceDiagram
    actor A as Admin
    participant P as Panel (sandbox plugin)
    participant M as Assistant module
    participant K as LnP Keycloak
    participant L as LnP APIs
    participant C as AI model
    participant D as Postgres
    A->>P: question
    P->>M: POST /chats/{id}/messages with admin token (HTTPS)
    M->>K: fetch realm keys, check token (HTTPS)
    M->>M: limits, lock, rude words, mask, stand-ins
    M->>D: start question, tokens used today (JDBC)
    M->>C: rules, knowledge, chat, question (HTTPS, stream)
    C-->>M: asks for a look-up
    M->>L: read set-up with admin token (HTTPS GET)
    L-->>M: data
    M->>C: allow-listed result
    C-->>M: answer, word by word
    M-->>P: SSE text events, then done
    M->>D: save answer, outcome, tokens
    P-->>A: answer, Open buttons, Useful / Not useful
```

**Where the code is:** `api/ChatController`, `chat/ChatService`, `tools/AdminTools`, `safety/*`, `chat/AnswerCheck`, `chat/PageLinks`;
panel `plugin/assistant/panel.js`.

## Flow 2. Send to the team, and Reach out to us

**Services it touches:** sandbox plugin, assistant module, Postgres, mail server.

1. The assistant could not answer and offers **Send to the team**, or the admin opens **Help**, **Reach out to us**.
2. The admin writes up to 1,000 characters and presses **Send**.
3. The module checks mail is set up and the hourly limit (5).
4. It saves the message first, then mails it with the chat and the account, reply-to the admin's email.
5. The question is marked as sent to the team. Nothing of this goes to the model.

```mermaid
sequenceDiagram
    actor A as Admin
    participant P as Panel
    participant M as Assistant module
    participant D as Postgres
    participant S as Mail server
    A->>P: Send to the team / Reach out to us
    P->>M: POST /reach-out (HTTPS)
    M->>M: mail set up? 5 an hour? 1,000 characters?
    M->>D: save message (JDBC)
    M->>S: send mail, reply-to admin (SMTP)
    M->>D: mark question sent to team
    M-->>P: sent, reply address
```

**Where the code is:** `api/ReachOutController`, `mail/TeamMail`.

## Flow 3. eGov's team turns a gap into an answer

**Services it touches:** partner dashboard website, content page, assistant module, the dashboard's Keycloak realm, the AI model, Postgres.

1. A team member signs in to the dashboard (realm `partner-dashboard`, `egov-viewer`) and opens **Help assistant**.
2. The page reads `/review/summary` and `/review/questions?only=gaps`.
3. **Write an answer** opens `/assistant-content/answer/{id}` with the admin's question and what the assistant said.
4. The member rewords the question for every account, writes the answer and presses **Save**.
5. The module asks the model whether another entry says something different; both are shown side by side if so.
6. On save (needs `assistant-editor`), a new version goes into `content` and `content_history`; the question is marked fixed.
7. From the next question, in every account, the new entry is used.

```mermaid
sequenceDiagram
    actor E as eGov editor
    participant W as Dashboard page Help assistant
    participant CP as Page Assistant content
    participant M as Assistant module
    participant C as AI model
    participant D as Postgres
    E->>W: sign in (Keycloak realm partner-dashboard)
    W->>M: GET /review/summary, /review/questions (HTTPS)
    E->>CP: Write an answer
    CP->>M: GET /review/questions/{id}, /content/access
    E->>CP: Save
    CP->>M: POST /content/check
    M->>C: compare with other entries (HTTPS)
    C-->>M: conflicts or none
    CP->>M: POST /content (assistant-editor)
    M->>D: content + content_history (JDBC)
    CP->>M: PATCH /review/questions/{id} fixed
```

**Where the code is:** `review/ReviewController`, `content/ContentController`, `ContentStore`, `ConflictFinder`, `tools/HelpChanges`;
`partner-dashboard/screens/Assistant.tsx`, `assistant-content/EntryForm.tsx`.

## Flow 4. Start-up with the assistant switched on

**Services it touches:** `sandbox-db` init container, Postgres, `sandbox` pod, `/sandbox/health`.

1. `sandbox-db` makes the schema and runs V1 to V5 (only what is new). With `GO_ON_AFTER_FAILURE=true` a failure does not stop the pod.
2. The dashboard module starts as usual.
3. `AssistantSettings` checks every `ASSISTANT_*` setting.
4. All right: the assistant starts; health shows it with the database state. Something wrong: the log names each setting, health says
   `NOT STARTED`, the dashboard is unaffected.

```mermaid
sequenceDiagram
    participant I as sandbox-db (init)
    participant D as Postgres
    participant P as sandbox pod
    participant H as /sandbox/health
    I->>D: create schema, migrate (Flyway, JDBC)
    P->>P: dashboard starts
    P->>P: check ASSISTANT_* settings
    alt all right
        P->>H: assistant UP, database state
    else missing or wrong
        P->>H: assistant NOT STARTED, dashboard as before
    end
```

**Where the code is:** `AssistantModule`, `AssistantSettings`, `AssistantNotSetUp`, `AssistantHealth`; `db/assistant/migration`.
