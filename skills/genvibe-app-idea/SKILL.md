---
name: genvibe-app-idea
description: Turns an app idea from the conversation into a GenVibe link. Use when the person wants a website, web app or mobile app built in GenVibe, or asks to send, open or start their idea in GenVibe.
---

# From a conversation to a GenVibe link

GenVibe builds web apps and mobile apps (iOS and Android) from a description. This skill writes the idea of the conversation as a short brief and turns it into a link through the GenVibe connector. Opening the link shows GenVibe with the brief already in its prompt box. Nothing is sent or built until the person presses Send there.

## When it fits

- The person has described an app or a website and wants it built, or asks to take the idea to GenVibe.
- The person asks what GenVibe can start from: its starter templates.

It does not fit when the person wants the code written here in the conversation, or wants an existing GenVibe project changed: the connector cannot see or change anyone's projects.

## Steps

1. Use what the conversation already holds. Ask only for what is missing and would change the app, in at most two or three short questions:
   - what the app is for and who uses it
   - the main screens or pages and what a person does on each
   - what it must remember (accounts, bookings, orders, posts)
   - the look: a mood, colours, a brand, a reference they named
   - a web app or a mobile app
2. Write the brief in plain sentences, in the person's own language and with their own words where they gave them. About a page at most (the connector takes up to about 5,000 characters). Leave out anything they did not ask for.
3. Keep secrets out of the brief: no passwords, keys, card numbers or private details of other people. Anyone who has the link can open the idea.
4. Call `start_app_build` with the brief as `description`, and `kind` set to `web` or `mobile` (`web` when unsure).
5. Give the person the link exactly as it came back, without shortening or rewriting it. Tell them that it opens GenVibe with the idea in the prompt box, that nothing is sent until they press Send, that they sign in or create an account there, and that the link works for 30 days.
6. When they would rather start from an existing design than from a description, call `list_starter_templates` (optionally with `kind`) and show the templates that fit, each with its link.

## What leaves the conversation

Only the brief, the kind of app and the name of the assistant go to GenVibe (`https://genvibe.pro/mcp`). GenVibe keeps the brief for 30 days so that the link can be short, then deletes it. The connector needs no sign-in and reads nothing from the person's GenVibe account.
