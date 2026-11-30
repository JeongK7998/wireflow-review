# XU Wireflow Review

<table>
<tr><td><a href="https://jeongk7998.github.io/wireflow-review/example/pottery-booking.en.html"><strong>▶ Try it without installing (booking page UX)</strong></a></td></tr>
</table>

English · [한국어](README.ko.md)

This AI skill helps anyone planning an app review its **structure and user flow** before choosing a visual design. It turns your notes or existing screens into a clickable wireflow of simple mock screens connected by arrows. Click through a task to see where each choice leads and spot any missing steps.

- **See the whole app.** Screens are grouped by task. Pick a path to highlight the buttons and numbered arrows that take someone from start to finish.
- **Try the easy-to-miss steps.** Go back after entering information, cancel halfway through, or retry after an error. Check where you land and what the app remembers.
- **Review changes before implementation.** Update the Wireflow from your project chat or from a screen in a connected preview. Send the changes you approve to your app development chat in one batch.

## Use it in your project

1. Open your project in an AI coding tool. A few notes about your app, a brief, or existing screens are enough to get started.
2. Paste these two lines into the project chat.

```text
https://github.com/JeongK7998/wireflow-review
Apply this skill to my project.
```

3. Open the preview your AI creates and follow one highlighted path. Try a change, review it in the mockup, then use **Copy development request prompt** and paste the result into your app development chat.

[How to use](release/HOW_TO_USE.md#english) · [AI setup guide](release/APPLY.md)

## A closer look

**Mobile · Follow one path across the whole app.** The numbered arrows show which button leads to the next screen. Nearby screens show where empty results or failures fit into the same flow.

[![Mobile overview with screens grouped by task and a seven-step path connecting the selected buttons](release/media/booking-mobile-en.png)](release/media/booking-mobile-en.png)

**Tablet · Compare two outcomes.** Trace what happens when someone backs out of an action and when they confirm it. The review panel shows the step under inspection and decisions that still need an answer.

[![Tablet flow showing the return and confirmation paths alongside the review panel](release/media/booking-tablet-en.png)](release/media/booking-tablet-en.png)

To explore before using your own project, download the demo and open it in a browser. [Download the English demo](release/example/pottery-booking.en.html?raw=1)

[Download the skill ZIP](release/wireflow-review-v0.7.1.zip?raw=1)
