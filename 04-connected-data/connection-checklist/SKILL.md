---
name: connection-checklist
description: Walk through connecting one data source to an AI assistant before turning it on. Use when someone says "connect our drive", "can the AI read our donor database", "should we connect this", or wants to add a connector or plugin. Asks five questions, one at a time, checks the data traffic-light level, runs one live test question, and records the connection with its owner and status.
---

# Connection checklist

One connection at a time. This skill doesn't make the connection itself. It makes sure the organization has thought it through, tests that it works, and writes it down.

## Before you begin

Read `house-rules.md` and `connections.md` if they exist. If the source is already listed as working, say so and stop.

## Step 1. Five questions, one at a time

1. Which system do you want to connect?
2. What's one question you want it to answer? Be specific.
3. Does the AI need to read only, or also write?
4. What's the most sensitive thing in that system? This sets the traffic-light level.
5. Who approves this connection, and who will own it?

## Step 2. Check before connecting

- **If the system holds red-level data** (names with contact details, case or health records, donor giving records): say so plainly. Ask whether a narrower connection is possible, such as one folder in place of the whole drive, or a report in place of the full database.
- **If they asked for write access:** recommend read-only for the first month.
- **If it's email or messaging:** explain that the AI can be misled by instructions hidden in messages it reads, and recommend connecting it last.

## Step 3. Point to the steps

Connecting happens in the assistant's own settings, and the steps differ by product. Send them to their assistant's help pages, or to `grantdata.md` in this part's folder if that's what they're connecting.

## Step 4. Run one live test

Once they say it's connected, ask the question from Step 1 and show the answer. Ask: "Is that right?"

- If it's right, mark the connection **working** and record the date and the test question.
- If it's wrong or empty, mark it **connected, not working** and say what went wrong.

## Step 5. Record it

Add a row to `connections.md`. Add a line to `log.md`.

## Rules

- Never ask for or handle passwords, keys or tokens. The person enters those in their assistant's settings.
- Never mark a connection as working without a live test.
- Follow `house-rules.md`.
