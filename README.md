# Scales Trainer

An interactive, multi-sensory tool for learning musical scales — built for
In-Spire Sounds CIC, an Oxford-based music and alternative-provision education
provider.

Every scale can be **seen, heard, read about, built by hand, tested and played
as a game**, so learners can come at the same idea in whichever way works for
them. It runs as a single self-contained web page — no install, no account, no
build step.

---

## Scales covered

All in **all 12 keys**:

| Group | Scales |
|---|---|
| Major | Major (Ionian) |
| Minor | Natural, Harmonic, Melodic |
| Modes | Dorian, Phrygian, Lydian, Mixolydian, Locrian |
| Pentatonic & blues | Major pentatonic, Minor pentatonic, Blues |
| Other | Chromatic |

Note spellings are calculated from interval formulas rather than stored by
hand, so unusual keys come out correctly — F♯ major gives E♯, and G♯ harmonic
minor gives the double-sharp F𝄪. The spelling engine is covered by tests.

---

## The four modes

**Explore** — pick a scale and key, then see it on a piano keyboard with scale
degrees marked, hear it ascending or descending at an adjustable tempo, and
read how it is built: step pattern, key signature, relative and parallel keys,
parent scale for the modes, and where the scale gets used. A clickable circle
of fifths shows how the keys relate.

**Practise** — the app names a scale and you build it on the keyboard, note by
note, with immediate feedback and a streak counter. A wrong note simply prompts
a retry rather than ending anything.

**Quiz** — auto-generated multiple-choice questions on key signatures, relative
minors, leading tones and scale membership. Questions come from the same engine
that draws the scales, so the answers are always consistent.

**Game** — a challenge mixing three round types: build the scale, name it by
ear, and quick-fire theory. Scales get harder as you climb the levels. Includes
points with streak multipliers, a mastery map tracking which keys you have
nailed, and unlockable badges. Progress is saved in the browser.

Difficulty is learner-controlled: the timer and the lives/hearts can each be
switched off, so the same game suits a confident learner chasing a high score
and someone who needs no time pressure at all.

---

## MIDI keyboard support

Connect a MIDI keyboard and play along — notes sound, light up, and act as
input in the Practise and Game build rounds. It is octave-tolerant, so playing
the right note in any octave counts.

**Works in:** Chrome, Edge and Firefox on a computer, and Chrome on Android.

**Does not work on iPhone or iPad.** Apple does not support the Web MIDI API in
Safari, and every iOS browser uses Safari's engine underneath. The app detects
this and says so rather than failing silently. Everything else works normally
on iOS.

**Important:** MIDI needs the page to be a top-level page. It will not work when
the page is embedded in another site's frame, or when an HTML file is opened
through a mobile file preview. Host it (below) and open the URL directly.

---

## Running it

One file, `index.html`, with no dependencies and no build step.

- **Hosted (recommended):** enable GitHub Pages on this repo —
  *Settings → Pages → Deploy from a branch → `main` / `(root)`*. The URL will be
  `https://<username>.github.io/<repo>/`. This is the route that supports MIDI
  and the easiest to share with learners.
- **Locally:** open `index.html` in a desktop browser (drag it onto a Chrome
  window, or Ctrl/Cmd+O). Opening it through a mobile file preview will show the
  layout but will not run it.

---

## Accessibility

Built with alternative-provision and SEND learners in mind:

- Piano keys are reachable by keyboard and switch access — arrow keys to move,
  Enter or Space to play — with spoken note labels and a visible focus ring.
- Scale notes are marked by **degree number as well as colour**, so nothing
  depends on colour vision, and highlighted keys keep visible edges so adjacent
  notes stay distinct.
- Light and dark themes and reduced-motion support follow system settings.
- Large touch targets and a horizontally scrolling keyboard for tablets.
- The game has no forced time pressure and no punishing fail states.

---

## Technical notes

- Single HTML file: markup, styles and script together, no libraries.
- Audio is synthesised with the Web Audio API — no audio files to load. Browsers
  require one tap or click before sound can start.
- The script is deliberately plain ASCII (musical symbols are escaped) so a
  downloaded copy cannot be broken by a character-encoding problem.
- Game progress is stored per-browser in `localStorage`; it does not sync
  between devices.

---

## Credits

Built for **In-Spire Sounds CIC** — youth music, creative industries and
alternative-provision education, Oxford.

## Licence

No licence has been set. Without one, default copyright applies and others may
not reuse the code. If you want other educators to be able to use and adapt it,
add a licence file — MIT is a common, permissive choice.
