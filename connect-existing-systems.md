---
layout: page
title: Connect your existing systems
permalink: /connect-existing-systems/
description: "A proposed path for Spring Boot applications to become usable by AI agents without being rewritten."
---

**Proposed, not built.** This page describes a design under discussion. It may change.
{: .note}

Many organisations run **microservices**: small applications that each look after one part of the business. An AI agent cannot easily tell what their data means. Rewriting them is slow and risky.

The idea is to make Sequeless a **facade** for AI agents: one front that they deal with, instead of calling your existing APIs directly. A **Spring Boot starter** (an add-on library for applications built with the Spring Boot framework) copies the models you choose into Sequeless. Your application keeps its own database and remains the **system of record**, the place that holds the official data.

## How it would work

<div class="seq">
<svg viewBox="0 0 780 768" role="img" aria-label="Sequence diagram of the handshake, sync and engage phases. The same steps are listed below."><rect x="10" y="12" width="140" height="40" rx="8" class="box"/><text x="80" y="37" text-anchor="middle" class="h">You</text><path d="M80 52V768" class="life"/><rect x="180" y="12" width="140" height="40" rx="8" class="box"/><text x="250" y="37" text-anchor="middle" class="h">AI agent</text><path d="M250 52V768" class="life"/><rect x="400" y="12" width="140" height="40" rx="8" class="box"/><text x="470" y="37" text-anchor="middle" class="h">Sequeless</text><path d="M470 52V768" class="life"/><rect x="620" y="12" width="140" height="40" rx="8" class="box"/><text x="690" y="37" text-anchor="middle" class="h">Your app</text><path d="M690 52V768" class="life"/><rect x="10" y="74" width="760" height="26" rx="6" class="ph"/><text x="20" y="92" text-anchor="start" class="h">Handshake: connect once</text><text x="275.0" y="129" text-anchor="middle" class="">meet my app</text><path d="M80 136H468"/><path d="M460 131L469 136L460 141"/><text x="580.0" y="167" text-anchor="middle" class="">hello</text><path d="M470 174H688"/><path d="M680 169L689 174L680 179"/><text x="580.0" y="205" text-anchor="middle" class="">here is what I know about</text><path d="M690 212H472" stroke-dasharray="5 4"/><path d="M480 207L471 212L480 217"/><text x="580.0" y="243" text-anchor="middle" class="">agreed, we are connected</text><path d="M470 250H688"/><path d="M680 245L689 250L680 255"/><text x="580.0" y="281" text-anchor="middle" class="">share existing records</text><path d="M690 288H472"/><path d="M480 283L471 288L480 293"/><rect x="10" y="308" width="760" height="26" rx="6" class="ph"/><text x="20" y="326" text-anchor="start" class="h">Sync: keep the copy current</text><path d="M690 360h26v18h-24m8-5-8 5 8 5"/><text x="680" y="373" text-anchor="end" class="">save an order</text><text x="580.0" y="405" text-anchor="middle" class="">send the changed order</text><path d="M690 412H472"/><path d="M480 407L471 412L480 417"/><rect x="10" y="432" width="760" height="26" rx="6" class="ph"/><text x="20" y="450" text-anchor="start" class="h">Engage: an agent asks and acts</text><text x="360.0" y="487" text-anchor="middle" class="">which EU orders are stuck?</text><path d="M250 494H468"/><path d="M460 489L469 494L460 499"/><text x="360.0" y="525" text-anchor="middle" class="">matching orders</text><path d="M470 532H252" stroke-dasharray="5 4"/><path d="M260 527L251 532L260 537"/><text x="360.0" y="563" text-anchor="middle" class="">ship this order</text><path d="M250 570H468"/><path d="M460 565L469 570L460 575"/><path d="M470 598h26v18h-24m8-5-8 5 8 5"/><text x="504" y="611" text-anchor="start" class="">check the rules</text><text x="580.0" y="643" text-anchor="middle" class="">webhook: please ship</text><path d="M470 650H688"/><path d="M680 645L689 650L680 655"/><path d="M690 678h26v18h-24m8-5-8 5 8 5"/><text x="680" y="691" text-anchor="end" class="">do the work, or refuse</text><text x="580.0" y="723" text-anchor="middle" class="">send the changed order</text><path d="M690 730H472"/><path d="M480 725L471 730L480 735"/></svg>
</div>

1. **Handshake.** You introduce your application to Sequeless. The application says what it knows about, and the two agree to work together. That description becomes the start of your **ontology**, a shared model of what your business data means.
2. **Sync.** The application sends its existing records, then each later change.
3. **Engage.** The agent asks Sequeless questions, not your APIs or database. To act, it asks Sequeless, which checks the rules and sends your application a **webhook**, a web request saying what is wanted. Your application does the work, and the result arrives through sync.

## A migration path

1. **Start with one service and a few models.** Agents can ask questions about them.
2. **Agree what things mean.** Add more services, and use the ontology to settle what an "order" or a "customer" is across them.
3. **Add actions.** Let agents request specific changes, which your application carries out.

## Good to know

- Your application is designed to keep running when Sequeless is unavailable.
- The copy can lag behind your application.
- Sync is one way, from your application to Sequeless. A copied record changes only when your application changes it.
- If your application refuses a request, the copy stays as it was.
- Records that belong to Sequeless itself, not copied from an application, are the only ones it changes directly.
- The first version targets Spring Boot 4 and models stored with JPA, the Java standard for saving objects in a database. Other sources are being explored.

The designs are open for review: [the starter](https://github.com/sequeless/sequeless-home/pull/1) and [other data sources](https://github.com/sequeless/sequeless-home/pull/2).
