# Your Face Woven by Cupids: the prompt

Open Claude Code, Antigravity or Codex in a new empty folder, put your photo in that folder as `me.jpg`
(head and shoulders on a plain light background works best), and paste this:

```
Build a single index.html (no libraries, no internet, no uploads, everything stays on my computer) that turns my
photo me.jpg into a portrait woven out of fine, colourful threads in a night sky, stitched live by a team of tiny
pink cupids, like AI agents working together. Then one cupid writes my name "Aarzoo" under it in glowing script.

THE SKY
- A dark night sky (near-black at the top to deep violet at the bottom) with faint blue and magenta haze, a few
  hundred stars plus some that twinkle as 4-point sparkles, dim moonlit clouds drifting slowly, a soft violet-grey
  cloud bank along the bottom (puffs fully inside their sprites, so no flat or blocky edges), rising gold and pink
  glitter, and a faint violet glow behind the portrait.

THE CUT-OUT (it must never crop me and never leave a white rim)
- Find the background colour from the photo's top and sides and flood-fill it from the edges (small search image).
- Redo it at full analysis resolution (about 460 px), then build a SOFT MATTE in a band a few pixels around the
  edge: for each band pixel take F = the colour of the nearest solid person pixel (spread outwards by BFS), then
  alpha = dot(C - B, F - B) / |F - B|^2 (B = background colour), and unmix its true colour B + (C - B) / alpha.
  Hair blended with a white backdrop gets a partial alpha and its real dark colour back. A pixel is "solid" if
  it is beyond the band or clearly unlike the background (distance > 230). Teeth, eyes and skin are never cut.
- Only the bottom 11% of the picture fades into the sky (so the hand and chin are kept), and the cut-off sides
  fade only in the last 15%.

THE PORTRAIT (made only of threads, and dense: no gaps)
- A smoothed structure tensor of the photo gives the flow; every thread is a streamline that runs ALONG the
  edges (across the gradient), so threads follow the hair, eyes, lips and face. A thread stops when the colour
  changes too much or it leaves the matte.
- Three passes, seeded on jittered grids in screen pixels: a thick soft underlay (spacing 5.5, width 6.5, alpha
  0.9) that covers every gap, the main weave of fine strings (spacing 3.6, width 1.5), and very fine short
  threads on the strongest 24% of edges (eyes, brows, lips, hair strands).
- Each thread takes the average photo colour along it, a little richer. The darkest hair and clothes lean
  gently toward plum, wine, rose, copper and chestnut (keep them close to real brown-black, never sky-blue),
  with one in eight lifted like a silk highlight. Thread opacity follows the matte, so wisps are faint threads.
- Bake finished threads into an offscreen layer; draw it in 3 px strips with a tiny sideways sine offset so the
  picture floats like threads in a breeze. A soft glow comes from a tiny, blurry copy of the layer added with
  'lighter' (refresh it every quarter second while weaving).

THE CUPIDS (28 on a laptop, 16 on a phone)
- Original, cute little cherubs drawn in code and pre-rendered as 24 flap frames: a big round baby head with
  golden curls, two big sparkly eyes, rosy cheeks, a tiny smile, PINK skin (so they stand out from my face), a
  lilac sash, small feathered wings, a soft pink glow, and a golden needle with a pink heart at its tip.
- Split the threads along a Hilbert curve into equal amounts of work, one patch per cupid, so they all finish
  together and never fly far. They fly in from the edges on curves, then each stitches its patch: the thread
  grows from its needle point. The weave takes 15 seconds.
- SUPER SMOOTH motion: every cupid flies on a critically damped spring (position and speed always continuous,
  in small sub-steps), follows a softened needle point instead of darting to each thread, turns round smoothly
  over half a second instead of flipping, and leans gently into its flight.

THE FINISH
- When the last thread is in: a subtle "wow" bloom of light over the portrait that settles to a soft glow, and a
  gentle shower of gold and pink sparkles drifting out of it.
- Every cupid flies away off the screen, except one, which stays to WRITE my name: render the name in a script
  font (pink-gold-lilac gradient, outlined in fine coloured threads, glowing), thin the letters to centre-lines
  (Zhang-Suen), split them at junctions into letter-sized strokes, and order them left to right. The cupid
  hovers just above the name and its golden thread runs down to a pen point that travels along those strokes;
  the letters appear only where the pen has been (a soft round brush on a reveal mask), with pen-lift hops
  between strokes. Then that cupid flies away too, leaving my portrait and my name glowing alone in the sky.
- The name is about 12% of the screen height and shrinks to fit narrow phone screens.
- After a while the portrait drifts away and the cupids fly back in to weave it again.

MUSIC (composed and synthesized live with the Web Audio API, no sound files)
- A gentle lullaby at 68 bpm over an 8-bar dreamy D-major progression: warm detuned string pads, a slow sine bass,
  a music-box arpeggio and a bell melody, through a long reverb. Soft harp plucks as threads are finished, always
  using notes of the chord that is playing, and a rising run of notes as the name is written.
- Browsers need one click first, so music starts on the first click, tap or key press (that click must not skip
  the show), with a small pulsing "♪ Click anywhere for music" hint ("Tap" on touch screens). A sound button
  turns it off and the choice is remembered.

CONTROLS AND PHONES
- Round glass buttons that fade when idle: Upload photo (also drag and drop), Name, Replay, Save PNG (the
  finished portrait and name, cupids gone), Sound. Keys U N R S M. Tap while weaving: finish at once; tap
  afterwards: a little burst of hearts.
- Works on laptop and phone: on a phone the portrait and name are centred together above the clouds, touch-action
  manipulation, safe-area padding for the buttons, and no rebuild when only the browser toolbar changes the height.
Then start a local server and open it in my browser.
```

Make it yours: say "change the name to <your name>", "make it HAPPY BIRTHDAY <name>", "make the cupids gold",
"make the weave slower" or "use a sunset sky instead".

Why a local server: browsers block reading pixels from a photo opened as a plain file, so the agent runs
`python3 -m http.server` (or uses Upload photo, which always works).
