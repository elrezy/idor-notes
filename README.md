# idor-notes

Personal methodology and checklist for finding **IDOR / Broken Object Level Authorization (BOLA)** vulnerabilities in web applications and APIs.

> Used only on programs where I am authorized to test (bug bounty / VDP scope). Responsible disclosure only.

---

## 1. Setup

- [ ] Two accounts on the target: **Account A** (attacker) and **Account B** (victim)
- [ ] If roles exist: one low-privilege and one high-privilege user (e.g. member vs admin)
- [ ] If organizations/teams exist: two separate orgs
- [ ] Burp Suite with separate browser profiles / containers per account
- [ ] Autorize or a similar extension to replay A's requests with B's session

## 2. Map the objects

For every feature, write down which objects it touches and how they are referenced:

| Feature | Object | Reference type | Endpoint |
|---|---|---|---|
| Invoices | invoice | numeric id | `GET /api/invoices/1042` |
| Messages | thread | UUID | `GET /api/threads/{uuid}` |
| Files | attachment | filename / hash | `GET /files/{hash}.pdf` |

## 3. Where IDs hide

- [ ] URL path: `/users/123/profile`
- [ ] Query string: `?id=123&account=456`
- [ ] JSON / form body: `{"user_id": 123}`
- [ ] Headers and cookies: `X-User-Id`, `X-Account-Id`
- [ ] GraphQL variables and node IDs (often base64: `VXNlcjoxMjM=` → `User:123`)
- [ ] WebSocket messages
- [ ] Export / download / share links
- [ ] Mobile or legacy API endpoints

## 4. Test cases

**Read**
- [ ] Swap A's object ID for B's on GET endpoints
- [ ] Try older API versions: `/v1/`, `/v2/`, `/internal/`, `/mobile/`
- [ ] Change the file extension or format: `.json`, `.xml`, `/export`, `/pdf`

**Write / delete**
- [ ] Swap the ID on PUT / PATCH / DELETE / POST endpoints
- [ ] Change the HTTP method on a read endpoint (GET → PUT/DELETE)
- [ ] Mass assignment: add `user_id`, `owner_id`, `org_id`, `role` to the body

**Bypass tricks**
- [ ] Parameter pollution: `?id=A_ID&id=B_ID`
- [ ] Wrap the ID in an array or object: `{"id":[B_ID]}`, `{"id":{"id":B_ID}}`
- [ ] Numeric variations: `123.0`, `0123`, `123%20`, `-123`
- [ ] Send the ID where the app normally infers it from the session
- [ ] Use IDs leaked in other responses (search results, invites, notifications, comments)

**Unpredictable IDs (UUID)**
- [ ] Look for endpoints that leak other users' UUIDs: member lists, mentions, public profiles, emails, invite links
- [ ] A UUID IDOR is still valid when the UUID can be obtained by an attacker

## 5. Confirm impact before reporting

- [ ] Can I access or modify **another user's** data, not just my own?
- [ ] What data exactly? (PII, financial, private messages, files)
- [ ] Can the IDs be enumerated (sequential) or obtained some other way?
- [ ] What is the worst realistic outcome? (account takeover, data leak at scale, deleting data)

Do **not** report:
- Access to your own objects
- IDs that are guessable but return 403 / 404
- Public data that is meant to be public

## 6. Report template

```
Title: IDOR on <endpoint> allows <attacker> to <read/modify/delete> <victim's object>

Summary
One or two sentences: what is vulnerable and the impact.

Steps to reproduce
1. Log in as Account A (attacker@example.com)
2. Log in as Account B (victim@example.com) and create <object>; note its ID: <id>
3. As Account A, send the following request:
   <raw request>
4. Observe the response contains Account B's <data>:
   <raw response, sensitive data redacted>

Impact
What an attacker can do, to how many users, and which data is exposed.

Suggested fix
Enforce object-level authorization: verify on the server that the
authenticated user owns or has access to the requested object.
```

## 7. Patterns seen in disclosed IDOR reports

Recurring patterns in public IDOR write-ups:

1. **Sequential IDs**: `/invoice/1042` → `/invoice/1041`
2. **GraphQL node swap**: replace another user's node ID in a query or mutation
3. **Session misbinding**: the server trusts an `user_id` in the body instead of the session
4. **Cross-tenant**: org A can reach org B's data by swapping `org_id`
5. **New features**: freshly shipped features often miss authorization checks

Habits of experienced hunters:
- Read about 20 disclosed "IDOR / Improper Access Control" reports on Hacktivity before testing a program
- If an endpoint has had IDORs fixed before, test it again from another angle
- Prefer wide-scope programs and programs with recent new features
- Do light recon, then "press every button" in the app manually
- Show impact at scale (many users), and try chaining with other bugs

## 8. Resources

- OWASP API Security Top 10: API1 Broken Object Level Authorization
- OWASP Testing Guide: Testing for Insecure Direct Object References
- PortSwigger Web Security Academy: Access control labs
- HackerOne Hacktivity: disclosed IDOR reports
