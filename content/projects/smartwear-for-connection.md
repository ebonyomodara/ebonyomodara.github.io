---
title: Smartwear for Connection
category: Product Design
pills: [Product Design, MVP]
cover: assets/project-photos/smartwear-for-connection-cover.png
---

<p class="lede">My team and I hacked hoodies so two people can send each other hugs and voice messages, and feel close even when they are apart.</p>

<dl class="facts">
  <div><dt>My role</dt><dd>Product designer<br><span>Team project</span></dd></div>
  <div><dt>Company</dt><dd>—</dd></div>
  <div><dt>Scope</dt><dd>Paired hoodie MVP and mobile app</dd></div>
  <div><dt>Outcome</dt><dd>Beat phones on feelings of closeness in testing</dd></div>
</dl>

## The problem

<p class="point">Most communication tech is designed to make contact efficient, not meaningful, so people who live apart can message all day and still not feel close.</p>

We set out to answer one question:

> *How can an enchanted everyday object encourage connection in a close relationship, compared to smartphone communication?*

We designed for people in long-distance relationships, like our personas Jane (21, a university student) and John (27, a PhD student). Both wanted to feel their partner's presence and spend less time on their screens while staying in touch.

<div class="two-col">
<figure>
<img src="assets/project-photos/smartwear-for-connection-persona-jane.png" alt="User persona: Jane, 21, a university student in a long-distance relationship">
<figcaption>Jane wants deeper connection and less screen time.</figcaption>
</figure>
<figure>
<img src="assets/project-photos/smartwear-for-connection-persona-john.png" alt="User persona: John, 27, a PhD student in a long-distance relationship">
<figcaption>John wants to feel his partner's presence while balancing work.</figcaption>
</figure>
</div>

## Why it mattered

<p class="point">Feeling connected to the people we love is a universal need, and everyday demands and screens get in the way of it.</p>

Our theme was **enchantment**: the experience of being amazed and emotionally touched in a positive way. We believed building it into everyday technology could make the moments between two people feel more meaningful, not just more efficient.

<figure>
<img src="assets/project-photos/smartwear-for-connection-concept-map.png" alt="Concept map showing relationships between care, love, support, connectivity, communication and enchantment">
<figcaption>Our concept map: how care, love, support, communication and enchantment connect.</figcaption>
</figure>

## What I did

<p class="point">I led the literature review, wrote the research protocols and built the companion app, and with my team designed, prototyped and tested the hoodie.</p>

Our answer was the **Lobit**: a lounging hoodie that pairs with a partner's hoodie. Hug yourself and your partner's hoodie gives a few seconds of vibration over their heart. Press a button to record a voice message, and it plays through your partner's hoodie.

- **What I owned:** the literature review on gaps in existing technology, the user research protocols and the mobile app prototype.
- **What I did with the team:** personas, ideation, the hoodie design, user research, the final evaluation, and prototypes from lo-fi to hi-fi, including the embroidery.

<figure>
<img src="assets/project-photos/smartwear-for-connection-storyboard.png" alt="Storyboard of Jane missing her partner, wearing the hoodie while relaxing, sending voice messages and feeling connected">
<figcaption>Our storyboard of how the Lobit would fit into Jane's day.</figcaption>
</figure>

### Sending a hug by hugging yourself

We wanted sending a hug to feel like a hug, not like pressing a button. We tested where people naturally put their arms when they hug themselves, and placed the hug sensor there.

<figure>
<img src="assets/project-photos/smartwear-for-connection-lofi-prototype-detailed.png" alt="Front and back of a lo-fi hoodie prototype with the sensor and heating placements mapped out">
<figcaption>The lo-fi prototype we used to find the sensor placement.</figcaption>
</figure>

<figure>
<img src="assets/project-photos/smartwear-for-connection-lofi-prototype.png" alt="Lo-fi prototype: an old hoodie with paper representations of sensors, heating filaments and speaker controls">
<figcaption>A later lo-fi prototype, with paper stand-ins for the sensors, heating and speaker controls.</figcaption>
</figure>

### Vibration instead of heat

Our first concept sent hugs as warmth.

<figure>
<img src="assets/project-photos/smartwear-for-connection-sketch.png" alt="Initial hoodie sketch showing embedded speakers, heat-up fabric, voice message buttons and emoji features">
<figcaption>Our first sketch, with heat-up fabric, speakers and voice message buttons.</figcaption>
</figure>

That changed for two reasons. Research told us to explore other sensations beyond heat, and hardware limits made the final call, so the hoodie uses a vibration motor over the heart.

### Hiding the technology

People in our research wanted a hoodie they'd actually wear, so we hid the buttons inside embroidered star and heart patches.

<figure>
<img src="assets/project-photos/smartwear-for-connection-controls.png" alt="Close-up of the controls: a microphone inside a star patch, and heat and play buttons inside a heart patch">
<figcaption>Close-up of the controls: the microphone sits in the star, the buttons in the heart.</figcaption>
</figure>

<figure>
<img src="assets/project-photos/smartwear-for-connection-hifi-prototype.png" alt="Front and back of the final hoodie with embroidered star and heart patches">
<figcaption>The final hoodie, front and back.</figcaption>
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

<figure>
<img src="assets/project-photos/smartwear-for-connection-hifi-interior.png" alt="Inside the hi-fi prototype: the vibration motor and circuit board in a sewn protective pouch">
<figcaption>Inside the hoodie: the vibration motor and circuit board sit in a sewn pouch.</figcaption>
</figure>

## Result

<p class="point">In testing, partners felt more connected and more delighted using the hoodie than using their phones.</p>

Pairs of partners (romantic or platonic) tried both the Lobit and their smartphones. We measured how present and enchanted they felt with the Networked Minds Social Presence Inventory and an Enchantment Adjective Checklist, followed by interviews.

<div class="two-col">
<figure>
<img src="assets/project-photos/smartwear-for-connection-testing.png" alt="A participant wearing the Lobit hoodie while another participant operates the sending armband">
<figcaption>The test setup: one partner wears the hoodie, the other sends from the armband.</figcaption>
</figure>
<figure>
<img src="assets/project-photos/smartwear-for-connection-research-tools.png" alt="The questionnaires used to measure social presence and enchantment">
<figcaption>The questionnaires we used to measure presence and enchantment.</figcaption>
</figure>
</div>

**The Lobit made partners feel more connected** than their phones did, across every social presence measure.

<figure>
<img src="assets/project-photos/smartwear-for-connection-results-social-presence.png" alt="Bar chart: the Lobit scored higher than phones on every social presence measure">
<figcaption>Social presence scores for the Lobit compared with phones.</figcaption>
</figure>

**It was more enchanting:** people felt more joy, excitement and delight with the Lobit.

<figure>
<img src="assets/project-photos/smartwear-for-connection-results-enchantment.png" alt="Radar chart: the Lobit condition scored higher than the phone condition on most emotional attributes">
<figcaption>Enchantment: the Lobit scored higher than phones on most feelings, such as joy and delight.</figcaption>
</figure>

**The two went together:** the more connected people felt, the more enchanted they felt too.

<figure>
<img src="assets/project-photos/smartwear-for-connection-results-correlation.png" alt="Line graph showing a positive correlation between social presence and enchantment in the Lobit condition">
<figcaption>Higher social presence went with higher enchantment.</figcaption>
</figure>

<!-- TODO (Ebony): add the number of participants if you have it. -->

## Reflection

- I loved the design process and the user research most. They shaped every decision, from sensor placement to hiding the buttons.
- Working closely as a team made a far more ambitious prototype possible than any of us could have built alone.
- With more time and budget, I'd build two complete hoodies, so both partners can send and receive, and explore the ideas we didn't get to.
