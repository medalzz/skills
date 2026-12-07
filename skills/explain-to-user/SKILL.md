---
name: explain-to-user
description: Investigate why the system behaves a certain way — an error message, a blocked action, an unexpected value — usually from a support ticket, and end with a short message in plain words for the system's user (no code, no SQL) explaining the cause and what to do. Use when the user asks "what causes this message", "why does this happen", "why can't the user do X", or pastes a ticket and asks for the cause. Explains and proposes; it doesn't change code or data.
---

# Explain to User

**The goal is one short message for the system's user** — someone who uses the screens every day and doesn't know what code, SQL or a database column is. Everything before it (searching the code, tracing conditions, confirming with a query) is how you get there; the developer sees that part, the user never does.

Example of the final message (Portuguese ticket):

> O bloqueio não é pela permissão do atalho 116. O manifesto 21592 possui CIOT vinculado à administradora (id 1), que está configurada com "Permite alteração do manifesto = Não". Com isso o sistema impede a remoção de itens do manifesto, independente da permissão do usuário. Para remover a minuta, é necessário alterar essa configuração no cadastro da administradora de CIOT ou cancelar o CIOT do manifesto.

Investigating is read-only: no code changes, no data changes, no comments on the ticket unless the user asks (Step 6).

## Step 1 — Read the ticket

If there's a ticket (a Jira key or link, a GitHub issue), read it: the exact message or behaviour, the screen, the record ids (manifest, invoice, user), the client/environment, and what support already checked ("the permission in atalho 116 is on"). Those facts decide between causes later — keep them.

No ticket: work from what the user wrote. If the exact message text is missing, ask for it — searching for a paraphrase wastes time.

## Step 2 — Find where it comes from

- **Search for the exact text** of the message (`git grep -n "<text>"`). Try a distinctive fragment if the full text doesn't match: messages get split across lines, concatenated, translated, or HTML-encoded (`&atilde;`, `ã`).
- Several hits (the same message on several screens): find the one for the screen in the ticket, and note the others — they matter for a fix.
- Say what you found in one line before going deeper: `Found the message in operacional/consulta_manifestoTerceiro.php:869`.

## Step 3 — Trace every condition that leads there

Work backwards from the message to **every** path that triggers it: the `if` around it, the variables it checks, and every place those variables get their value — including overrides further down that win over the obvious source. For each cause:

- **Where**: `file:line`, and a short quote of the code that decides it.
- **What it means in the system**: the table/column, the setting and the screen where it's changed (`sistema/consulta_administradora_ciot.php:633`), the permission and where it's granted.
- **Which one wins** when more than one applies.

Number the causes. Don't stop at the first one: the obvious cause is often the one support already ruled out.

## Step 4 — Explain the most likely cause

- **Match the causes against the ticket's facts.** "The user already has the permission, so the most likely cause is #2" — say what rules each one in or out.
- **Intended behaviour or bug?** Say it plainly. Often the block is intended and only the message is misleading ("the block is intended; the message gives the wrong reason") — that's a different answer from "this is a bug".
- **Don't call it confirmed** until data confirms it. Until then it's "most likely".

## Step 5 — Say how to confirm it

Give read-only checks the user can run, built from the code you traced:

- **SQL queries** with the record ids from the ticket filled in, and placeholders only where you don't know the value (`<user's id>`). `SELECT` only — never anything that writes.
- **For each query, what each result means**: "returns `permite_alteracao_manifesto = 0` → it's this configuration, not a bug"; "returns nothing or `1` → something else is going on; keep investigating".
- Name the environment/database to run them on, if the ticket says which client it is.

You can't see the client's data, so ask the user to run them and paste the result.

## Step 6 — When the result comes back

Conclude in a few lines: what the result confirms, tied back to the code (`$remove_itens = 0` at `file:line`, whatever the user's permission says). Then:

1. **The message for the user** — this is the main output. Put it first, clearly marked, ready to paste. Rules:
   - **The ticket's language** (Portuguese for a Brazilian client).
   - **Only words the user sees in the system**: screen names, shortcuts (atalho 116), field and setting labels in quotes with their value ("Permite alteração do manifesto = Não"), record numbers (manifesto 21592, minuta 152154). **Never** file names, functions, variables, tables, columns, SQL, `0`/`1` flags, or "the code".
   - **Structure**: what it's *not* (if support suspected something else) → the real cause, on this record → what the system does because of it → what to do to get it done. Usually 3–5 sentences, one paragraph.
   - **Options for the user**, inside the message, in plain words ("alterar essa configuração no cadastro da administradora de CIOT ou cancelar o CIOT do manifesto").
   - No apology, no greeting, no "the investigation showed". Just the explanation.
2. **For the developer, after the message** — a few lines, not part of the message: side effects of each option the user wouldn't think of (a setting that applies to every manifest using that administrator — the client's decision).
3. **Possible code fix** (also for the developer), when the message or behaviour misleads: what you'd change (e.g. a separate message for this case), and where else the same message appears — say whether you checked those other places or not. Offer to do it on a branch named after the ticket (`bugfix/DEV-17986`); don't start unless the user says so.

If the result doesn't match any cause, say so and go back to Step 3 with what you now know.

## Posting to the ticket

Only when the user asks. Then:
- Post the text **exactly** as the user gave or approved it.
- Report what was posted and where (the ticket, the comment id).
- Say whether it went out **public or internal**. A public comment on a ticket linked to a customer portal can reach the client; if the user may have meant it for the team only, offer to change it to an internal note.

## How to write it

- Until the message: lead with the answer, then the evidence. One line of progress while searching is enough ("Found the message in …; now reading the condition that triggers it").
- Every claim about the code gets a `file:line`. Quote only the lines that decide it.
- Short sections, numbered causes, one line per option. No long preamble, no restating the ticket.
- Separate what the code shows from what only the data can show.

## Limits

- **Read-only investigation**: no code edits, no commits, no branch until the user asks for the fix.
- **No queries that write**, and none run against a client database on your own — give them to the user.
- **No comment on the ticket** unless the user asks.
- **Never present a likely cause as confirmed** before the data says so.
