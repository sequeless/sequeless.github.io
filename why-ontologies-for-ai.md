---
layout: page
title: Why ontologies for AI
permalink: /why-ontologies-for-ai/
description: "How an ontology gives AI agents typed meaning, a readable way to query and checks on what they write."
# Set one of these to show the recorded demo, e.g. /assets/demo/orders.mp4 or /assets/demo/orders.gif
demo_video:
demo_gif:
---

An **AI agent** is a program that uses a large language model (**LLM**) to decide what to do next, then does it by calling other software. To work on your business data, it has to know what the data means and what it is allowed to change.

An **ontology** is a written model of your business: the kinds of things you have, such as orders, their properties, such as a total, and the rules they follow. You write it with two web standards. **OWL** describes the types. **SHACL** describes **shapes**, which are rules a record must satisfy, such as "every order has a total".

**Sequeless is a prototype.** This page is about the ideas. It has no login or built-in LLM connection, so try it with test data.
{: .note}

## AI problems and Sequeless answers

<div class="table" markdown="1">

| AI problem | Sequeless answer |
|---|---|
| LLMs guess what data means | The ontology gives every type and property a name and a data type. A program can ask for that description. |
| Agents write invalid data | Adds and edits are checked against the types and SHACL shapes. A record that breaks one is rejected, with the reason. |
| Agents overstep permissions | A **guard** is a condition on a change of state, such as shipping an order: `self.owner == principal`. The **principal** is whoever is asking. |
| Agents need a safe way to read | A readable filter language that asks questions and cannot change data. You can wrap it as a tool for your agent. |
| No trace of what the agent changed | Each record notes who created it and last changed it, and when. Each state change that fires is listed. |

</div>

## Before and after

This compares an agent given direct access to database tables with an agent that only calls the Sequeless API.

<div class="compare">
<div class="card">
<h3>Agent on raw tables</h3>
<dl>
<dt>Meaning</dt><dd>Infers it from table and column names.</dd>
<dt>Validation</dt><dd>Only what the database constraints cover.</dd>
<dt>Permissions</dt><dd>Whatever the database account can do.</dd>
<dt>Auditability</dt><dd>Depends on the logging you set up.</dd>
</dl>
</div>
<div class="card">
<h3>Agent through Sequeless</h3>
<dl>
<dt>Meaning</dt><dd>Reads the types, properties and states from the API.</dd>
<dt>Validation</dt><dd>Adds and edits are checked against your ontology.</dd>
<dt>Permissions</dt><dd>Guards on state changes.</dd>
<dt>Auditability</dt><dd>Created and last-changed details, plus a list of fired state changes.</dd>
</dl>
</div>
</div>

A well configured database can also restrict and log access. The difference Sequeless aims for is that meaning and rules are written in one place.

## Demo: "Which EU orders are stuck?"

{% if page.demo_video %}
<video class="demo" controls preload="metadata" src="{{ page.demo_video | relative_url }}">Your browser cannot play this video. The script below shows the same steps.</video>
{% elsif page.demo_gif %}
<img class="demo" src="{{ page.demo_gif | relative_url }}" alt="Recording of the order demo described below">
{% endif %}

The agent's lines are a script: no LLM is built in. The requests and refusals are what the prototype returned when we sent them by hand, shortened to the relevant fields.

The model behind it:

```turtle
ex:Order a owl:Class .

ex:OrderShape a sh:NodeShape ;
  sh:targetClass ex:Order ;
  sh:property [ sh:path ex:total ; sh:datatype xsd:decimal ;
                sh:minCount 1 ; sh:minInclusive 0 ] .

# the one allowed change of state: Paid -> Shipped
# guard: self.owner == principal
```

This is an extract. The full model also declares the `region`, `owner` and `placedOn` properties, limits each property to one value, and defines the two states.

**1. A person asks.** "Which EU orders are stuck?"

**2. The agent turns the question into a filter.** "Stuck" is not something the model defines, so the agent states its reading: paid, not yet shipped, and placed before 1 December.

```text
region is 'EU' and state is 'Paid' and placedOn is less than '2026-12-01'
```

**3. Sequeless answers.** One order matches.

```json
{ "totalItems": 1,
  "items": [ { "type": "Order", "state": "Paid",
    "properties": { "total": 129.0, "region": "EU",
                    "owner": "alice", "placedOn": "2026-11-20" } } ] }
```

**4. The agent tries an invalid update**, setting the total to -5. SHACL rejects it.

```json
{ "status": 400, "title": "Validation failed", "source": "shacl",
  "violations": [ { "property": "total",
    "message": "Data value \"-5\"^^xsd:decimal is not greater than or equal to 0" } ] }
```

**5. The agent tries to ship the order.** It is not the owner, so the guard refuses.

```json
{ "status": 409, "title": "Transition not available",
  "detail": "Only the owner can ship this order" }
```

## Questions

### Do I need to know OWL or RDF?

To use data through the API, no: requests and answers are ordinary JSON. To define your types and rules, you need to write some OWL and SHACL, or have someone who can. **RDF** is the standard underneath both. It writes facts as three-part statements. [Part 3 of the course](https://sequeless.org/learn/#part-3) teaches RDF from the beginning.

### How is this different from a semantic layer?

A **semantic layer** usually gives business names and calculations to data held elsewhere, mainly for reports. Sequeless holds the records itself, checks changes to them and runs automation when they change.

### How is it different from a graph database?

A **graph database** stores things and the links between them, and lets you query those links. Sequeless is not a graph database: it keeps records in PostgreSQL and uses the ontology to decide what a valid record is.

### How is it different from RAG?

**RAG** (retrieval-augmented generation) finds relevant text and hands it to an LLM to read. Sequeless answers exact questions about structured records, such as which orders are unshipped, and accepts changes. The two can be used together.

### Can I connect it to an LLM?

Not out of the box. There is no MCP server (MCP, the Model Context Protocol, is a common way to plug tools into AI assistants), no function-calling definitions and no chat feature. There is a REST API (ordinary web requests) with an OpenAPI description (a machine-readable list of those requests), so you can write your own tools that call it. The [APIs page]({{ '/apis/' | relative_url }}) compares that description with Hydra, which lets a client discover the API while it runs. A thin MCP server over Hydra is on the roadmap.

If you do, give the agent only the requests it needs, and use test data.

## AI-readiness check

Answer yes or no for the system you have today.

1. Could an agent tell what a "customer" means in your system?
2. Are your data rules written down where software enforces them, whichever program writes the data?
3. Can an agent look up data without also being able to change it?
4. Is it clear who, or what, may make each important change?
5. Can you tell afterwards what an agent changed, and when?
6. When a change is refused, does the caller get a reason it can act on?

Each "no" is a gap to close before an agent works on live data. The table above shows the ideas Sequeless uses to approach them.

<div class="actions"><a class="btn primary" href="{{ site.github_org }}/sequeless-prototype">Explore the prototype</a></div>
