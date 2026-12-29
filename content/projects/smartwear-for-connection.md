---
title: Smartwear for Connection
category: Product Design
pills: [Product Design, MVP]
tools: [Figma, Miro, Arduino ESP32]
cover: assets/project-photos/smartwear-for-connection-cover.png
---

<p class="lede">My team and I hacked hoodies so two people can send each other hugs and voice messages, and feel close even when they are apart.</p>

<dl class="facts">
  <div><dt>My role</dt><dd>Product designer<br><span>Team project</span></dd></div>
  <div><dt>Company</dt><dd>—</dd></div>
  <div><dt>Scope</dt><dd>Paired hoodie MVP and mobile app</dd></div>
  <div><dt>Outcome</dt><dd>Beat phones on feelings of closeness in testing</dd></div>
</dl>

<p class="facts-tools"><span>Tools</span> Figma, Miro, Arduino ESP32</p>

<div class="glance">
<h2>At a glance</h2>
<dl>
  <dt>Problem</dt><dd>Most communication tech is designed to make contact efficient, not meaningful, so people who live apart can message all day and still not feel close.</dd>
  <dt>Why it mattered</dt><dd>Feeling connected to the people we love is a universal need, and everyday demands and screens get in the way of it.</dd>
  <dt>What I did</dt><dd>I led the literature review, wrote the research protocols and built the companion app, and with my team designed, prototyped and tested the hoodie.</dd>
  <dt>Result</dt><dd>In testing, partners felt more connected and more delighted using the hoodie than using their phones.</dd>
</dl>
</div>

## The problem

We set out to answer one question:

> *How can an enchanted everyday object encourage connection in a close relationship, compared to smartphone communication?*

We designed for people in long-distance relationships, like our personas Jane (21, a university student) and John (27, a PhD student). Both wanted to feel their partner's presence and spend less time on their screens while staying in touch.

Our answer was the **Lobit**: a lounging hoodie that pairs with a partner's hoodie. Hug yourself and your partner's hoodie gives a few seconds of vibration over their heart. Press a button to record a voice message, and it plays through your partner's hoodie.

## My role

**What I owned**

- The **literature review** to find the gaps in existing technology
- The **user research protocols**
- The **mobile app** prototype

**What I did with the team**

- Personas, ideation and the hoodie design
- User research and the final evaluation
- Prototypes from lo-fi to hi-fi, including the embroidery

## Key decisions

### Sending a hug by hugging yourself

We wanted sending a hug to feel like a hug, not like pressing a button. We tested where people naturally put their arms when they hug themselves, and placed the hug sensor there.

<figure>
<img src="assets/project-photos/smartwear-for-connection-lofi-prototype-detailed.png" alt="Front and back of a lo-fi hoodie prototype with the sensor and heating placements mapped out">
<figcaption>The lo-fi prototype we used to find the sensor placement.</figcaption>
</figure>

### Vibration instead of heat

Our first concept sent hugs as warmth. Research told us to explore other sensations beyond heat, and hardware limits made the decision for us: the final hoodie uses a vibration motor over the heart.

### Hiding the technology

People in our research wanted a hoodie they'd actually wear, so we hid the buttons inside embroidered star and heart patches.

<figure>
<img src="assets/project-photos/smartwear-for-connection-hifi-prototype.png" alt="Front and back of the final hoodie with embroidered star and heart patches">
<figcaption>The final hoodie. The star holds the microphone and the heart holds the hug and play buttons.</figcaption>
</figure>

### An app for settings, not for chatting

To keep people off their screens, the app only handles setup, settings and notifications. All the communication happens through the hoodie.

<figure class="video">
<video controls muted playsinline preload="metadata" poster="assets/project-photos/smartwear-for-connection-app-demo-poster.png" aria-describedby="lobit-video-desc"><source src="assets/project-photos/smartwear-for-connection-app-demo.mp4" type="video/mp4"></video>
<figcaption id="lobit-video-desc">Walkthrough of the Lobit companion app on a phone, starting from the Get Started screen (12 seconds, no sound).</figcaption>
</figure>

**How it works:** two Arduino ESP32 boards talk to each other over MQTT. On the sending side, a pressure sensor detects the hug and a microphone records messages. On the receiving side, a vibration motor and speakers play them back. With limited time and budget, we built one sending device (an armband) and one receiving device (the hoodie).

<figure>
<img src="assets/project-photos/smartwear-for-connection-hardware-diagram.png" alt="Diagram of data flowing from the sending device's pressure sensor and microphone to the receiving device's vibration motor and speakers">
<figcaption>How a hug and a voice message travel between the two devices.</figcaption>
</figure>

## Outcome

Pairs of partners (romantic or platonic) tried both the Lobit and their smartphones. We measured how present and enchanted they felt with the Networked Minds Social Presence Inventory and an Enchantment Adjective Checklist, followed by interviews.

- **The Lobit made partners feel more connected** than their phones did, across every social presence measure.
- **It was more enchanting:** people felt more joy, excitement and delight with the Lobit.
- **The two went together:** the more connected people felt, the more enchanted they felt too.

<figure>
<img src="assets/project-photos/smartwear-for-connection-results-social-presence.png" alt="Bar chart: the Lobit scored higher than phones on every social presence measure">
<figcaption>Social presence scores for the Lobit compared with phones.</figcaption>
</figure>

<!-- TODO (Ebony): add the number of participants if you have it. -->

## Reflection

- I loved the design process and the user research most. They shaped every decision, from sensor placement to hiding the buttons.
- Working closely as a team made a far more ambitious prototype possible than any of us could have built alone.
- With more time and budget, I'd build two complete hoodies, so both partners can send and receive, and explore the ideas we didn't get to.
