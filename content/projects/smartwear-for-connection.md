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

## Project Overview

With the core themes of social presence and enchantment, my team and I created the **Lobit** — a lounging hoodie which sends virtual hugs and voice messages to mimic physical closeness. We brought this design to life in order to increase emotional connectivity between two people.

**Users can pair up with a significant other through another hoodie.** Hugs can be sent to the other by hugging oneself, where, in turn, the other hoodie provides a few seconds of vibration to the heart, generating a feeling of intimacy. Additionally, users can send voice messages to their partner through the hoodie itself, which plays through speakers in the partner's hoodie.

### The Problem

In reality, most communication tech is primarily **designed to make communication more efficient, and not necessarily more meaningful.**

### The Goal

The identification of these problems alongside the project theme of enchantment led to the realization of our final research question:

> *How can our enchanted everyday object encourage connectivity in a close relationship compared to smartphone communication?*

## My Responsibilities

- Conducted **a literature review** to identify the gaps of existing technology
- Designed the hoodie with the team
- Created **user personas** with the team
- Participated in **ideation** with the team
- Designed **user research protocols**
- Conducted **user research** with the team
- Created a mobile application
- Created **low-mid and high-fidelity prototypes** with the team

## The Context

### An Enchanted Everyday Object For Social Connectivity

**Enchantment** is often defined as the subjective experience of being amazed and emotionally touched in a positive way. Thus, enchanting qualities integrated into technology hold the potential to elevate interpersonal interactions.

**The focus of connectivity stemmed from our personal experiences and values regarding the relationships in our lives**. Ideation was based on the assumption of the universal need to connect to others, and that the realization of this need can be disrupted by everyday demands.

**Using these principles, we brainstormed insights, patterns, and design considerations** for bringing these goals to life.

![Concept map showing relationships between care, love, support, connectivity, communication, and enchantment](assets/project-photos/smartwear-for-connection-concept-map.png)

## User Research & Personas

We created two primary user personas to guide our design:

![User Persona: Jane - 21, female university student in a long-distance relationship](assets/project-photos/smartwear-for-connection-persona-jane.png)

**Jane** (21, Female) — A university student in a long-distance relationship with good technical experience and some familiarity with wearable technology. Her goals included keeping in touch with her partner, creating deeper connections, managing long-distance communication, and reducing screen time while staying connected.

![User Persona: John - 27, male PhD student in a long-distance relationship](assets/project-photos/smartwear-for-connection-persona-john.png)

**John** (27, Male) — A PhD student in a long-distance relationship, also tech-savvy but with no prior wearable experience. His goals were to communicate regularly with his partner, feel his partner's presence, manage time between relationship and work, and reduce screen time while staying connected.

## Design Process

### Ideation

Our initial concept involved a hoodie that allowed partners to send and receive voice messages and hugs via heat. We designed an accompanying mobile application to configure the hoodie's usage.

<figure class="video">
<video controls muted playsinline preload="metadata" poster="assets/project-photos/smartwear-for-connection-app-demo-poster.png" aria-describedby="lobit-video-desc"><source src="assets/project-photos/smartwear-for-connection-app-demo.mp4" type="video/mp4"></video>
<figcaption id="lobit-video-desc">Walkthrough of the Lobit companion app on a phone, starting from the Get Started screen (12 seconds, no sound).</figcaption>
</figure>

To understand the user experience, we created storyboards and customer journey maps showing how the product would fit into daily life.

![Storyboard showing Jane's journey: missing her partner, wearing the hoodie while relaxing, sending voice messages, and feeling connected](assets/project-photos/smartwear-for-connection-storyboard.png)

### User Research & Refinement

We conducted brief user research focusing on:
- Phone usage for social connections
- Impact of push notifications
- Experiences with wearable technology
- Design opinions and willingness to use
- Factors for increased usage
- Perceptions of originality

**From this research, we identified the need to:**
- Explore exclusive modalities **beyond heat** for the hoodie
- Improve **aesthetics** by hiding button features or making them customizable
- Optimize **hoodie length** for comfort
- Allow customization options for turning features on/off and choosing color/design
- Develop an **accompanying app** for enhanced coordination and notification functionalities

### Prototyping

We created multiple iterations:

![Initial hoodie design sketch showing embedded speakers, heat-up fabric, voice message buttons, and emoji features](assets/project-photos/smartwear-for-connection-sketch.png)

1. **Low-fidelity prototype** — Initial sketches showing sensor placement, heating, and speaker locations

![Low-fidelity prototype testing - front and back hoodie with mapped sensor and heating placements](assets/project-photos/smartwear-for-connection-lofi-prototype-detailed.png)

2. **User testing phase** — Testing to determine optimal hug sensor placement based on how users naturally hug themselves

![Final lo-fi prototype - old hoodie with paper representations of sensors, heating filaments, and speaker controls](assets/project-photos/smartwear-for-connection-lofi-prototype.png)

3. **Refined lo-fi prototype** — Yellow representing heating placement, blue representing sensor placement

![Close-up of lo-fi prototype controls - microphone with star encasement and heat/play buttons with heart encasement](assets/project-photos/smartwear-for-connection-controls.png)

4. **Final lo-fi prototype** — Complete hoodie with fake sensors, heating filaments, and speakers sewn on top

## Implementation

**The main change, due to hardware constraints, was the use of vibration instead of heat.** Additionally, due to time and money constraints, we created one sending device and one receiving device rather than two fully developed prototypes.

**The sending prototype** consisted of an armband with a pressure sensor where participants hugged themselves to send a hug, plus a microphone for recording voice messages.

**The receiving prototype** included the hoodie with a vibration motor and headphones to hear voice messages.

![Hi-fi prototype displaying the front and back of the final hoodie with embroidered star and heart attachments](assets/project-photos/smartwear-for-connection-hifi-prototype.png)

![Inside view of hi-fi prototype showing vibration motor and circuit board in sewn protective pouch](assets/project-photos/smartwear-for-connection-hifi-interior.png)

### Hardware Architecture

The system used:
- Arduino ESP32 microcontrollers for both sending and receiving
- MQTT broker for communication between devices
- Pressure sensor for detecting hugs
- Vibration motor for haptic feedback
- Audio module for voice recording and playback

![Hardware system diagram showing data flow between sending device (pressure sensor + microphone) and receiving device (vibration motor + speakers)](assets/project-photos/smartwear-for-connection-hardware-diagram.png)

## Evaluation

### Research Methodology

We designed an evaluation to assess usability, enchantment, and feelings of connectivity. Participants (platonic or romantic partners) experienced two conditions:
- **Experimental condition:** Using the Lobit
- **Control condition:** Using smartphones

We measured outcomes using:
- Semi-structured interviews
- Social Presence Checklist (Networked Minds Social Presence Inventory)
- Enchantment Adjective Checklist

![Testing setup showing participant wearing the Lobit hoodie while another participant operates the sending armband](assets/project-photos/smartwear-for-connection-testing.png)

### Key Findings

![Research questionnaire and assessment tools used for evaluating social presence and enchantment](assets/project-photos/smartwear-for-connection-research-tools.png)

**The Lobit increased users' sense of social presence**, making them feel more connected to their partners compared to smartphones.

![Bar chart comparison showing Lobit outperformed phones across all social presence measures](assets/project-photos/smartwear-for-connection-results-social-presence.png)

**Users experienced higher levels of enchantment** (e.g., joy, excitement, delight, energized) with Lobit than with their phones.

![Spider/radar chart showing enchantment dimensions - Lobit condition (red) scored higher than phone condition (blue) across most emotional attributes](assets/project-photos/smartwear-for-connection-results-enchantment.png)

**Higher scores in social presence correlated with higher enchantment scores**, suggesting a link between emotional connectedness and enchantment in technology.

![Line graph showing positive correlation between social presence and enchantment in the Lobit condition](assets/project-photos/smartwear-for-connection-results-correlation.png)

## Reflection

My involvement in this project ranged from initial design and brainstorming sessions, literature reviews, user persona development, ideation, research protocol design, user research, digital prototyping, and embroidery. I found great satisfaction in the design process and conducting user research, which provided invaluable insights for development and final evaluation.

Working collaboratively with a team was a gratifying experience, and the culmination of our efforts made the creation of the Lobit worthwhile. While the allocated time for research proved adequate, there was potential for further exploration.

---

**Thank you for exploring my portfolio.**
