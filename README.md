# Fidget box

A quiet room of ten small digital fidget toys for restless hands. No scores, no timers, nothing to win — just something to do with your hands for a minute.

## The fidgets

- **Squish** — press and drag the soft blob; it pushes back.
- **Spin** — drag the three-armed spinner and fling it.
- **Pop** — pop twenty bubbles, then start a fresh sheet.
- **Click** — one big soft button that goes thock.
- **Knob** — turn the dial in little clicking steps.
- **Slider** — ratchet the thumb across twelve notches.
- **Joystick** — push the springy stick around; let go and it snaps back.
- **Switch** — flick the toggle; it clicks over and snaps into place.
- **Wobble** — tip the weighted figure and watch it rock itself upright.
- **Rattle** — shake the egg rattle; it hisses softly and settles.

## Opening the page

The whole room is one self-contained HTML file, `index.html`. There is nothing to install and nothing to build.

1. Download the repository (green **Code** button → **Download ZIP**) or clone it:

   ```
   git clone https://github.com/hcochrisg-spec/fidget-box.git
   ```

2. Open `index.html` in any modern browser — double-clicking the file is enough. The page unpacks itself in the browser; no internet connection is needed.

If you'd rather serve it locally, run this from the folder containing the file:

```
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

Sound starts on your first click and can be turned off with the **Sound on / Sound off** button at the bottom of the page. Everything also works from the keyboard: Tab to a fidget, then use the arrow keys, Space or Enter.
