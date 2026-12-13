# The bar for a security finding

A security review that lists thirty "findings" and none you can act on is worse than none: people stop reading. This is
the bar a finding has to clear before it goes in the report. It came from putting a simple review checklist beside
[Cloudflare's security-audit skill](https://github.com/cloudflare/security-audit-skill) (MIT) and writing down what
the checklist was missing.

## 1. A boundary and a result

A finding names four things:

- **who** can do it (the lower-trust caller: a stranger, a signed-in user of another tenant, a webhook sender),
- **what they send,**
- **which control** should have stopped them,
- **what they reach or do** (another tenant's rows, an admin role, a message sent in someone's name).

A missing best practice with no path to a result (a header, a cookie flag that changes nothing in this app) is not a
finding. List it under "Hardening", unranked. A checklist tells you where to look; it is not a list of findings.

## 2. Two verdicts

- **Confirmed:** you read every step of the path in the code you have.
- **Needs validation:** it depends on something the repository does not show: a hosting setting, a database dashboard
  switch, a proxy, DNS, a provider's behaviour. Say the exact missing fact and who can check it. It gets no severity,
  and you never guess the setting either way.

Only confirmed findings are ranked. A severity can't be higher than the result you can show.

## 3. A coverage list

One line per way in (pages, server actions, route handlers, webhooks, cron routes, storage, admin screens, workers):
covered, not checked (and why), or out of scope. Never "looks fine" for a surface you did not read. One pass never
covers everything; the list says honestly what this one did.

## 4. A second check

Every critical or high finding is read again by a fresh reader (another person, or an agent that had no part in the
review) from the file and line alone, trying to break the path. What it cannot follow is dropped or becomes "needs
validation".

## 5. No malformed findings

Before the report goes out, drop any finding that lacks its file and line, its boundary and result, a concrete fix, and
the test that would catch it again.

## The report, in short

```
1. high: <one sentence>  (file:line)  confirmed, second check held
   Who and what: <the caller, what they send, past which control, reaching what>
   Fix: <the change>
   Test: <the test that catches it again>
Needs validation: <the hypothesis, the missing fact, who can check it>
Hardening: <best practices with no reachable path>
Coverage: <each surface: covered, not checked (why), out of scope>
```
