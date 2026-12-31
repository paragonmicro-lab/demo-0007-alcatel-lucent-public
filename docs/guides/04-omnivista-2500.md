---
title: "Lab 4: OmniVista 2500, the management view (coming soon)"
version: 0.3.0
date: 2026-12-31
---

# Lab 4: OmniVista 2500, the management view *(coming soon)*

> **Version 0.3.0 · draft · 2026-12-31** · class/guides/04-omnivista-2500.md

!!! warning "Not available yet"
    This lab is being built. Your instructor will tell you if it is part of your class.

## What you will learn

How the same switches look through **OmniVista 2500**, ALE's network management system, running in our own lab. You sign in with your class
Microsoft account and get a **read-only** role: you can see everything and change nothing.

**Time:** 20 minutes · **Before you start:** [Lab 3](03-fabric-as-code.md) done

## How the lab is set up for this lab

Your class group in Microsoft Entra maps to a read-only OmniVista role at sign-in (through the lab's directory gateway).
OmniVista reads the switches over SNMPv3 with a read-only account. [Lab diagram](lab-diagram.md).

<!-- 🎬 video slot 04-omnivista-2500: sign in with Microsoft, inventory, topology, health, a refused change -->
<video controls preload="metadata" playsinline width="100%" poster="img/04-omnivista-2500.jpg">
  <source src="img/04-omnivista-2500.mp4" type="video/mp4">Your browser does not play this video.
</video>
<sub>🎬 *Lab 4: OmniVista 2500. Watch it, then follow the same steps below.*</sub>

---

## 4.1 Sign in with Microsoft

## 4.2 Inventory and topology

The two chassis, their links, and the devices behind them.

## 4.3 Health

Alarms, interface usage, hardware state.

## 4.4 Read-only means read-only

Try a change and see it refused.

!!! success "Done when"
    You have signed in, found both chassis, and seen a change refused.

## Thank you

That was the last lab. Ask your instructor for anything you want to see again.
