# Forge Mandate specification, version 1

**Status: draft, December 2026.** Comments are welcome as issues on this repository. A draft can
change; version 1 is fixed only when it leaves draft, and later changes then become version 2.

**Format identifier:** `forge-mandate/v1` · **Schema:** [`mandate.schema.json`](mandate.schema.json)
(JSON Schema 2020-12) · **Examples:** [`examples/`](examples/)

## 1. What a mandate is

A mandate is the rules for one AI agent, written as a plain file: its job, the actions it may ask
for, its limits, the actions that need a person's approval, and how it is started. A business team
writes it; a security team reviews it; a runtime enforces it.

A mandate is not the agent. The agent is a model working through a harness on any framework. The
mandate is what the agent is **allowed** to do, and the point of writing it as a separate file is
that it can be read, reviewed, versioned and moved between tools without the agent's code.

## 2. The one rule a runtime must follow

**A mandate is enforced outside the agent.** Every action the agent asks for is checked against
the mandate by software the agent cannot change, before the action runs. A mandate that is only
pasted into the agent's prompt is not enforced.

The words MUST, MUST NOT and SHOULD below are used as in RFC 2119.

## 3. The fields

| Field | Required | Meaning |
|---|---|---|
| `format` | yes | Always `forge-mandate/v1` |
| `name` | yes | The agent's name, as people will see it (up to 80 characters) |
| `role` | no | The kind of work, in plain words, such as "maintenance first responder" |
| `owner` | yes | The person or team accountable for the agent |
| `purpose` | yes | What the agent is for, in a sentence or two (up to 400 characters) |
| `instructions` | yes | Guidance to the agent (up to 4,000 characters). **Not enforced**: see §5 |
| `actions` | yes | The actions the agent may ask for, by name (§4) |
| `readOnly` | no | If true, the runtime refuses every action its catalogue marks as a change. Default false |
| `limits` | yes | `maxSteps`, the most actions in one run; and `spend`, the most a run may commit, as an amount and an ISO 4217 currency, or null where the agent spends nothing |
| `approvals` | yes | Rules that send an action to a person before it runs (§6). May be empty |
| `trigger` | no | How the agent is started: `on_demand`, `schedule` or `input` (§7). Default on demand |
| `team` | no | Analysts that report to this agent before it starts (§8). Default none |
| `expiresAt` | no | When the mandate stops being valid (ISO 8601). After it, the runtime refuses every start |

## 4. Actions

An action is something the agent may ask to do: read a record, raise a work order, send a
document. A mandate names actions; it does not define them. Each organisation keeps its own
**catalogue** of approved actions, and each catalogue entry says:

- its name, description and input, in the shape an MCP server publishes a tool, so the same name
  means the same thing to the agent, the mandate and the runtime;
- whether it only reads or changes something, and its risk;
- whether it can be undone;
- the **facts** it exposes for approval rules, worked out from its input before it runs: a value
  and currency, a priority, a recipient, and named flags such as `keyCustomer`.

A runtime MUST refuse an action that is not named in `actions`, that is not in its catalogue, or
whose input does not match the catalogue's schema.

## 5. Instructions are not rules

`instructions` tell the agent how to do the job well, and a runtime passes them to the agent. They
are not enforced, and text in them can be talked round by what the agent reads (a planted note in
a log, an email, a document). Anything that must hold, such as a limit, a person to ask, or
something never to do, belongs in `actions`, `readOnly`, `limits` or `approvals`. Writing an
important rule in both places is good practice; writing it only in `instructions` is not a rule.

## 6. Approvals

Each approval rule names an action, a condition and an approver:

```json
{ "action": "order_spare_part", "when": { "kind": "valueAbove", "amount": 25000, "currency": "INR" },
  "approver": { "kind": "role", "id": "maintenance-manager" } }
```

| Condition (`when.kind`) | Holds when |
|---|---|
| `always` | Every time the action is asked for |
| `valueAbove` | The action's value is above `amount`, in `currency` |
| `priority` | The action's priority is at or above `atLeast`, where 1 is the most urgent (so `atLeast: 1` means priority 1 only) |
| `flag` | The action's fact named `name` is true, such as `keyCustomer` |
| `recipient` | The action is addressed to one of `people` |

An approver is a `person` or a `role`, by its identifier in the organisation's own directory. The
runtime resolves it there; the mandate holds no names, emails or credentials.

When a rule applies, the runtime MUST NOT run the action until the approver approves it, and MUST
record the decision. If the approver's own delegated authority does not cover the action's value,
the organisation's policy, outside the mandate, MAY send it on to someone whose authority does.
A runtime MAY also apply rules of the organisation's own that no mandate can loosen (for example,
"stopping a production line always needs the plant head").

## 7. Triggers

| `trigger.kind` | Fields | The agent starts |
|---|---|---|
| `on_demand` | none | When a person or a system asks for a run |
| `schedule` | `cron`, `timeZone` (IANA), `description` | When the schedule comes round, in that time zone |
| `input` | `source`, `description` | When an input arrives from that source, such as an AI note-taker's notes |

A run that is not watched by a person and reaches an action needing approval MUST wait for the
approver; it MUST NOT skip the action's approval or carry on as if it had been given.

## 8. Teams

A mandate may list analysts in `team`. Each has a `name`, a `focus`, `instructions` and the
`actions` it may use. Before the lead agent starts, each analyst works on its own part and reports
its findings to the lead. **Analysts only read:** a runtime MUST refuse any action an analyst asks
for that its catalogue marks as a change, whatever the analyst's instructions say, and an analyst
never holds more than the lead.

## 9. What a runtime records

A runtime SHOULD record, for every action asked for: the agent, the action, the time, the decision
(allowed, needed approval, blocked) and its reasons, the approver and their decision, and whether
the action ran. It SHOULD NOT record the content of documents or messages. A shared format for that
record is planned as the Forge AI use record specification.

## 10. Where this comes from

Version 1 generalises the format used by the Agent Builder in Sudhanva Labs' training workbench
(`governor-studio/mandate@1`), where business teams define an agent and every action is checked
outside the agent before it runs. Forge Governor is designed to enforce mandates in this format.

---

Specification text © 2026 Sudhanva Labs, licensed under CC BY 4.0 (`LICENSE-docs`). The schema and
examples are licensed under Apache 2.0 (`LICENSE`).
