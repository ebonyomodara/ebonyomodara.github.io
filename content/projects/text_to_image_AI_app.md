---
title: Can we use text-to-image AI for language learning?
category: Research
pills: [Implementation Insights, Live App, Qualitative Research]
cover: assets/project-photos/text-to-image-ai-app-cover.png
---

<p class="lede">For my Master's thesis, I designed and tested an app that uses text-to-image AI to help young learners practise writing in a second language.</p>

<dl class="facts">
  <div><dt>My role</dt><dd>Researcher and designer</dd></div>
  <div><dt>Company</dt><dd>Utrecht University<br><span>Master's thesis · 2024–2025</span></dd></div>
  <div><dt>Scope</dt><dd>Young learners and educators</dd></div>
  <div><dt>Outcome</dt><dd>Working prototype that educators found promising</dd></div>
</dl>

## The problem

<p class="point">Teachers need engaging, adaptive ways for young learners to practise writing in a second language that also show the learner's real level.</p>

My research question was: *can text-to-image generation give insight into the language young second-language learners produce?*

## Why it mattered

<p class="point">If a learner's written description becomes an image, they get instant visual feedback on their writing, and teachers get a record of how their language is developing.</p>

To get the picture they want, learners refine their words. Their prompts and edits can then be analysed to assess how their language is developing.

<figure>
<img src="assets/project-photos/text-to-image-ai-app-prompt-walkthrough.png" alt="A learner's written prompt and the image it generates">
<figcaption>The core idea: a learner writes a prompt, sees the image and refines their words to get closer to what they meant.</figcaption>
</figure>

## What I did

<p class="point">I reviewed the research, built a working prototype in Python and Gradio, tested it with young learners, interviewed educators, redesigned it and validated it with a survey of educators.</p>

This was my solo Master's thesis. I researched second language acquisition for young learners, visual learning and testing methods, then designed, built and tested the platform with learners and educators (teachers and curriculum experts).

<figure>
<img src="assets/project-photos/text-to-image-ai-app-intro-screen.png" alt="Intro screen of the text-to-image language learning app">
<figcaption>The tutorial screen that introduces the platform.</figcaption>
</figure>

### Designing with educators, not just for learners

A tool like this only reaches a classroom if teachers trust it. Interviews with educators set the requirements: it had to adapt to each learner's first language, to different classrooms and learning goals, keep students engaged, and generate safe images.

### Guided creation instead of a blank prompt box

A blank box is hard for a young learner. Based on the pilot with young learners and the educator interviews, the final interface guides learners step by step through writing, generating and refining.

<figure class="video">
<video controls muted playsinline preload="metadata" poster="assets/project-photos/text-to-image-ai-app-walkthrough-poster.png" aria-describedby="tti-video-desc"><source src="assets/project-photos/text-to-image-ai-app-walkthrough.mp4" type="video/mp4"></video>
<figcaption id="tti-video-desc">Demo of the final interface: a learner types a prompt, generates an image and gives feedback on it (26 seconds, no sound).</figcaption>
</figure>

### AI for safety and support, behind the scenes

Behind the interface, AI does the work that keeps learners safe and unstuck: a safety check on every image, a help chat, translation, and high-quality image generation.

### Logging every step so teachers can assess

Educators said they need more than the final picture. The platform stores the prompt and image, how well the learner followed the instructions, their feedback, the keywords they used and every iteration.

<figure>
<img src="assets/project-photos/text-to-image-ai-app-platform-flowchart.png" alt="Flowchart of the guided creation process, from writing a prompt to generating, reviewing and refining the image">
<figcaption>The guided creation flow, and the data it records for teachers at each step.</figcaption>
</figure>

## Result

<p class="point">Educators found the approach promising, especially for independent practice. The work became my Master's thesis at Utrecht University.</p>

They were most positive about a custom platform with guided creation, interaction logging and safe image generation, and saw it working for:

- Independent student practice (their strongest recommendation)
- Developing vocabulary, spelling and writing
- Assessing vocabulary, spelling and writing, including summative assessment

Beyond my platform, the findings show how text-to-image systems can support language learning even with existing tools.

<figure>
<img src="assets/project-photos/text-to-image-ai-app-presentation.png" alt="A slide from the thesis defence presentation">
<figcaption>Defending the thesis at Utrecht University.</figcaption>
</figure>

## Reflection

- **New skills:** prototyping in Python, building a Gradio UI, prompt engineering for interactive AI, debugging AI-generated code, and hosting a platform publicly.
- **Favourite part:** interviewing educators and turning many real-world perspectives into requirements.
- **What's next:** the big open question is whether prompting really reflects how children use language. I'd study prompting with many more young learners and compare it with existing assessment methods.
