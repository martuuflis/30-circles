# 30 Circles — case study

> Written to drop into the portfolio's case study template (same section order as *A tool for teachers to track students progress* and *Creating an e-commerce to find the right second-hand motorbike*). Text in `[brackets]` is a placeholder for you to fill in or check.

---

**Product Strategy / Interaction Design / Design Engineering**

# A creativity challenge that fits in your pocket

Turning a classic design-thinking warm-up into a playful mobile game, designed, built and shipped in three days and measured from day one.

| Company | Sector | Project time | Year |
|---|---|---|---|
| Personal project | Consumer / Play | 3 days + 1 iteration | 2026 |

**[Play it →](https://martuuflis.github.io/30-circles/)**

---

## About 30 Circles

The 30 Circles exercise is a well-known creative warm-up, made popular by IDEO's Tim Brown. You get a sheet with 30 empty circles and a few minutes to turn as many of them as you can into recognizable objects: a clock, a planet, a face, a donut. It's simple, it's fun, and it makes a point quickly: we filter our own ideas too early, and fast, loose ideas beat slow, perfect ones.

`[Check this is true for you: ]` I've used it in workshops and with my UX/UI students. It always works in a room. It doesn't work anywhere else: it needs a printed sheet, a pen, a timer and someone to run it.

## My role in this project

I owned the project end to end: the product idea, the interaction and visual design, the copy, the front-end build and the analytics. I worked with an AI coding agent as my engineering partner. I designed the screens and set the direction, and I reviewed and art-directed every build in the browser and on real phones until it felt right.

I wanted to see how far a senior designer can take an idea alone when the cost of building drops close to zero, without giving up the craft and rigor I'd expect from a team project.

## Challenge: take a paper exercise out of the workshop room

The goal was a version of the exercise anyone could play alone, on their phone, in under five minutes, and want to share. I set three goals:

**1. Make it instant**
No sign-up, no install, no instructions to read. One tap from a link to drawing.

**2. Make drawing feel good on a phone**
Freehand drawing on a small touch screen is easy to get wrong. If drawing feels clumsy, the exercise stops being about creativity and becomes a fight with the tool.

**3. Make it spread on its own**
With no marketing budget, the end of the game had to be the growth loop. The result should be something people *want* to post.

### My tasks

- Product framing & scoping
- Interaction design & user flows
- Visual design & motion
- UX writing
- Front-end build (with an AI coding agent)
- Analytics & instrumentation
- Device QA & iteration

---

## Design process

I kept the process short and close to the material. I scoped the smallest version that kept the exercise's core intact. Then I prototyped it directly in the browser and tested it on real phones, fixing what I saw on the same day. On a three-day project, the build *was* the prototype, so every decision got checked on a real device within minutes instead of in a static mockup.

Over three days I shipped 36 small, focused changes, then came back a few weeks later for a round of improvements based on what I'd learned. Each change was narrow enough to judge on its own: one interaction, one breakpoint, one line of copy.

### Understanding the original exercise

Before designing anything, I wrote down what makes the paper version work, so I'd know what I couldn't lose:

- **Time pressure.** The timer is what stops people judging their own ideas. Without it, people overthink.
- **Quantity over quality.** The score is *how many* circles you fill, not how good they are.
- **The reveal.** The best moment in a workshop is when everyone holds up their sheet. Seeing all your circles together is the reward.

I also wrote down what *doesn't* work on paper: you need materials and a facilitator, and once the session ends nothing remains.

---

## Key decisions

### 1. One circle at a time, not a grid of 30

The obvious move was to copy the paper sheet: 30 circles on one screen. On a phone that gives you circles about the size of a fingertip, which is far too small to draw in.

I turned the sheet into a **deck of cards**. Each circle gets the full width of the screen, and **Next** slides the finished card away to show a fresh one underneath, in a new color. This had three effects:

- **Drawing got easier.** A big canvas makes finger drawing realistic.
- **Pace became physical.** Tapping Next and watching the card slide away feels like progress, and it speeds you up.
- **The reveal got stronger.** Because you never see all your drawings while you play, the end screen showing them together lands as a real surprise.

The trade-off: you can't go back and add to an earlier circle like you can on paper. I accepted that, because it pushes people further toward the exercise's main lesson: move on, don't polish.

### 2. The minimum set of tools

I limited the toolbar to **pen, eraser, undo and redo**. Colors, stroke widths and shapes were all easy to add and all would have hurt the experience: every extra choice is a decision you make while the clock is running, and that's exactly the self-editing the exercise is supposed to switch off.

The work went into making those four tools feel right instead: a smaller drawing circle and tighter grid on small screens, no text selection on long-press, a single tap that leaves a dot (so eyes and freckles work), and light haptic feedback on key actions.

### 3. A timer you feel, not one you read

Three minutes is short. The timer sits in a pill at the top and drains as a ring, with the time remaining underneath. A circle counter (`07/30`) sits next to it and updates the moment you tap Next, not after the animation ends. It's a small detail, but a delay there made the game feel like it hadn't registered the tap.

### 4. The result is designed to be shared

The end screen shows every circle you drew in a grid with a personal headline ("You turned 12 circles into objects in 3 minutes, well done!"). The game turns that card into a **shareable image**.

I designed sharing around each platform instead of one compromise:

- **On mobile**, the button opens the native share sheet with the image, a ready-to-post line ("…Think you can beat that?") and the link, so sharing is a single tap into WhatsApp, Instagram or LinkedIn.
- **On desktop**, where native sharing with files isn't reliable, it becomes **Download as an image**. The download button is hidden wherever native sharing works, so people never have to choose between two buttons that do nearly the same thing.

Link previews were part of the same loop: a custom social image, title ("30 Circles — ready to spark creativity?") and description, so a shared link looks good before anyone taps it.

### 5. Personality as a feature

A game about creativity shouldn't look like a form. I built the identity around a hand-drawn feel: a handwriting typeface, a dotted-paper background, wobbly hand-drawn circles, a soft pastel palette that changes from card to card, and bouncy transitions between screens. The favicon is a tilted smiley in a yellow circle.

The playfulness has a job: it tells people *this is low-stakes, nobody's grading you*. That's the mindset the exercise needs to work.

---

## The solution

**Intro screen**
One sentence of instruction and one button: "Take on the 30 circles challenge! Turn as many blank circles as possible into recognizable objects in 3 minutes." Hand-drawn circles (a clock, a planet) float around the button to show what you're supposed to do without explaining it.

**Drawing screen**
A full-width circle on dotted paper, the timer and counter at the top, the four tools and Next at the bottom, all reachable with one thumb. Each Next slides in a fresh card in a new color.

**End screen**
All your drawings in one grid, a personal headline and a single primary action, share (mobile) or download (desktop), plus a way to play again.

`[Add screenshots / screen recording of the three screens here. A short video of the card-slide interaction would be the strongest visual on the page.]`

---

## Measuring it

Even a side project deserves to be measured. I added privacy-friendly analytics (Umami, no cookies) and tracked the full funnel as events instead of just page views:

| Event | What it tells me |
|---|---|
| `game_started` | Intro → play conversion |
| `circle_drawn` (with circle number) | How far people get, and where they drop off |
| `game_finished` (timer vs. completed) | How many run out of time vs. finish all 30 |
| `result_shared` / `result_downloaded` | Whether the growth loop works |
| `game_restarted` | Replay intent, the clearest sign people enjoyed it |
| `linkedin_clicked` | Whether the game drives traffic back to me |

`[Fill in with real numbers from Umami, e.g. "X% of visitors start a game, the average player fills Y circles, Z% share their result." Real figures will be the strongest part of this case study for senior roles. Leave this section out rather than estimating.]`

---

## Iterating after launch

Testing on more devices after launch surfaced issues I'd never have found in a desktop browser:

- **Android share images** rendered the circles overlapping and clipped. I rebuilt how the image is drawn so it matches across platforms.
- **A single tap didn't leave a mark** on touch screens. People expect to be able to tap a dot for an eye, so I fixed it.
- **The end-screen card was clipped** at the top on some desktop sizes and hidden behind the fixed buttons on mobile. I adjusted spacing per breakpoint.

A few weeks later I added a subtle **attribution link** to the intro screen, timed to appear just after the intro animation settles so it never competes with the start button, and tracked its clicks.

---

## Learnings

**Cutting scope is the design work.** The most important decisions on this project were about what to leave out: no grid, no colors, no accounts, no leaderboard. Every addition I said no to kept the game true to the exercise.

**On a phone, the details are the product.** Most of my time didn't go into the main flow. It went into a counter that updates instantly, a single tap that leaves a dot, and a share image that looks right on Android. Those details are what make something feel polished.

**AI changes what one designer can ship, not what good design needs.** Working with an AI coding agent let me go from idea to a live, instrumented product in three days. It didn't make product decisions, notice that a timer felt off or judge an animation's timing. Clear intent, taste and close review on real devices are still where the quality comes from, and they matter more when building is this fast.

## Next steps

- Use the analytics to tune the core loop. If most people stop well before 30, the time limit or circle size may need adjusting.
- Explore a **facilitator mode** that brings the game back to the room it came from: one link for a whole workshop, with everyone's results revealed together on a shared screen.
- Test whether a gentle "beat your score" prompt increases replays without adding pressure.

---

**Let's work together!**
