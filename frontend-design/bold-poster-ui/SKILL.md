---
name: bold-poster-ui
description: "Use when designing or restyling a web page, app, game or share image in the bold poster style: one bright accent on white, huge condensed type, few taps, mobile first."
---

# Bold poster UI

A calm interface with one loud moment. Screens are nearly empty, the type is huge, one colour does all the work, and every tap earns its place. It was first made for "Are you authentic?", a mobile quiz game.

If the project already has a brand, keep its accent colour and typeface and apply the rest.

## Principles

1. **Every tap must earn its place.** Count the taps from arrival to result before designing, then remove some. A tap on an answer also moves on, with no Next button. Repeat visits skip anything already seen.
2. **No typing and no long lists.** Offer the likeliest answers as buttons first. For a long list, go group, then item, with at most 16 choices a screen. Use free text only when nothing else can work.
3. **One idea per screen, without scrolling**, down to a 360x560 phone.
4. **One accent, used for meaning.** It marks the start screen, the chosen answer, the main yes, progress and the share picture. Everything else is neutral. No gradients, no second brand colour.
5. **Nothing decorative without a reason.** If someone could ask "why is that there?", remove it or make it explain the product. A real example of the result beats any illustration.
6. **The result is made to be shared.** Design the share picture as carefully as the home screen.

## Look

```css
:root {
  color-scheme: light dark;
  --bg: light-dark(#fff, #121212);
  --ink: light-dark(#111, #f7f7f5);
  --soft: light-dark(#5c5c58, #b3b3ad);   /* secondary text */
  --tile: light-dark(#f1f1ee, #262624);   /* buttons to choose from */
  --press: light-dark(#e4e4df, #343431);
  --hot: #ffd400;                          /* the one accent, always with #111 text */
}
```

- Dark mode is the same design on near-black, never a tinted colour. The start screen stays the accent colour in both.
- Red `#e5301b` appears only as a mark, such as a line through a wrong guess.
- **Type:** Archivo (Open Font License). Big names and titles use its condensed cut (width 70, weight 900) at line-height .84 to .98. Questions use weight 800 at 25 to 40px with letter-spacing -.03em. Body is 16 to 18px at weight 500 to 650. Nothing on screen is below 13px.
- **Shapes:** filled tiles with a 14px radius and 8px gaps, no borders. The main button is ink on the background, 60px high. Shadows only under a picture that can be shared.
- **Drawings:** flat shapes, thick dark outlines, white and the accent.

## Layout

- **Phone:** the question sits directly above its answers, at the bottom, in reach of a thumb. Spare space goes above the question. Back and Skip are quiet text at the very bottom.
- **Answers:** short ones go in two columns, long ones in one. Tap targets are at least 48px high.
- **From 900px wide:** two columns, with what we ask on the left and what you tap on the right, up to about 1160px.
- **Start screen:** a full page of the accent colour with the title, one line of promise, one real example of the result, one button and one line of small print. Word the button as what the person wants ("Guess me"), not "Start".
- **Result screen:** a short reaction, the picture, then one big Share button visible without scrolling. Save, Copy and Play again are quiet.
- Size big type by its own column, not the window: `container-type: inline-size` on the column and `cqw` on the text. Type sized in `vw` gets cut off on wide screens.

## Words

Short, plain and a little cheeky: "You fooled us", "And it's right. Rude." Speak to the person as "you", and let the share picture speak as "I". Never make someone feel left out: "You're a new one for us", not "We don't support your country".

## Motion

- The tapped tile fills with the accent for about 170ms, then the next screen slides up 10px over about 220ms.
- One moment of delight at the reveal, such as the name popping in. Nothing else moves.
- Respect `prefers-reduced-motion`.

## The share picture

1080x1350, set out like a joke a stranger can follow:

1. The question, small, then the person's own answer, larger. Without the question, strangers don't get it.
2. The outcome, huge, in condensed capitals.
3. The truth or punchline, in the person's voice.
4. An illustration that belongs to the result.
5. A dark strip with the product's name, a dare ("Can it guess you?") and the address.

Also:

- Shrink it to 160px wide. The outcome must still read.
- Prefer the funniest or drawn answer. Skip "something else" and "none of these".
- Test the longest names, accented capitals such as Ü, and two-line cases.
- On phones, share the image file with a link. On computers, copy the picture. Always leave a way to save it.
- Give each shared link its own 1200x630 preview showing that result, and greet the friend who opens it with it.

## How to work

1. Use the current product on a phone-sized screen. Count the taps, and list what scrolls, what is a long list and what has no reason to be there.
2. For a big redesign, and if the user is happy to use agents, have two or three build different directions, then a separate critic compare them. Pick one and take the best parts of the others.
3. Build with real content, including the longest text and the most options.
4. Look at screenshots of every screen, in light and dark.
5. Get a critique from someone who didn't make it, fix what is real, and repeat once.

## Check before finishing

- [ ] 320, 360 and 390px phones, and laptops and desktops at 1024, 1280, 1440, 1728, 1920 and 2560px. Nothing is cut off or scrolls sideways.
- [ ] Every question or item measured by script, not only a few by eye.
- [ ] Text contrast of at least 4.5:1, and visible keyboard focus.
- [ ] A double tap doesn't answer the next screen. The first tap after loading works.
- [ ] The browser's Back button and a reload keep the person's place.
- [ ] Failed saving and failed sharing say so plainly and offer a way on.
- [ ] Say what was not tested, such as the share menu on a real phone.
