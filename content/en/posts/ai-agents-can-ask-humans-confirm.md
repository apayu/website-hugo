---
title: "AI agents can ask, but only humans confirm"
date: 2026-12-15T20:00:00+08:00
draft: false
tags: [security, ai, mcp]
---

In December, Muse launched in Taiwan, and a lot of people were talking about it on Threads. It made me wonder: if someone told Muse, "Book a grooming appointment for my dog next Saturday," how would that work with FurBooker?

FurBooker is a booking system for grooming salons. Salons use FurBooker to manage appointments, and pet owners can book through LINE, the most popular messaging app in Taiwan.

So I built it. Now a pet owner can tell Muse exactly that, and Muse checks their pets, then sends a request to the salon.

I designed the flow, and AI wrote the code. I decided that Muse can only send a booking **request**, not make a booking. I also wanted to know **who** sends each request, so the owner must log in with LINE before Muse can do anything.

## Treat the AI like any other user

An MCP server can receive requests from many places: Muse, other AI agents, or even a simple script. So the server checks everything Muse sends, just like a form field from a browser. The only thing it trusts is the token, because the server encrypted it itself.

## The token decides who you are

Muse can choose the pet and the date, but not the user. The server gets the user from the token. So if Muse sends someone else's pet, the server simply can't find it, because it only searches the user's own pets.

## Tool descriptions are steering, not security

The tool description tells Muse to confirm the pet, date and time with the owner before sending. But Muse can ignore it, so we check everything on the server. pahud calls this kind of instruction "steering" in his [article about Muse](https://notes.pahud.dev/muse-gate-how-it-works/): a rule written in a prompt is a policy, but a check on the server is a mechanism.

## The AI can ask, but only a human can confirm

Muse only sends a request, so the salon can reject it. If Muse picks the wrong date, or a web page tricks it into booking something strange, a real person sees the request in the app before anything happens. The AI can ask, but only a human can confirm.

## Takeaway

If you build an MCP server, design it as if the AI will make mistakes, or will be tricked. Check everything on the server, and let a human make the final decision.
