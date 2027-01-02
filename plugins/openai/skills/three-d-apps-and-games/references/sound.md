# Add music, effects and voices

Sound carries much of the mood. Plan it with the picture, and keep every App
complete and understandable without it.

## Get music

In this order:

1. Files the person owns or brings.
2. Music made for the App by a music model. Find the models and prices with
   `list_ai_models` (`taskType: "music-generation"`), say what the pieces you plan
   will cost, and generate after the person agrees. If they asked for a model or an
   amount already, keep to it.
3. No music. Silence with good effects is better than a weak tune.

Do not compose melodies or loops in code. Oscillators and note lists sound cheap next
to generated or recorded music.

Generate with `generate_ai_music`, using the input fields the listing gives for that
model. Copy the result into the App, for example to `public/music/`, as
`assets-and-media` explains. Never pass sound through the chat as text.

Write the prompt from the App: place, mood, tempo, instruments, and what it has to
leave room for. For a loop, ask for steady energy, no intro, no ending and no fade.
Most Apps need one good piece. A second one helps where the mood really changes.

## Get effects and voices

- Use recordings that the person owns or whose licence allows it. Firecloud's model
  list has music and speech and no model for sound effects, so say when effects are
  missing and which ones would help.
- A very short tick or click for a button may come from code. Impacts, steps, engines,
  weather and creatures need recordings.
- Make speech with `generate_ai_speech`, after agreeing on the cost, and show the
  words as text too.
- Vary what repeats: two or three recordings, and a pitch that changes by up to 5%.
- Place sounds in the scene with `PositionalAudio`, so that people hear where
  something is.

## Play one piece of music at a time

Browsers allow sound only after a click or a key. This player waits for that, fades
in, stops the old piece before the new one, and is silent in a hidden tab.

```ts
// src/sound/Music.ts
/** Plays one piece of music at a time and fades between pieces. */
export class Music {
  private player: HTMLAudioElement | null = null;
  private fade = 0;
  private wanted: string | null = null;
  private muted = false;

  constructor(private volume = 0.5) {
    const retry = () => this.sync();
    window.addEventListener("pointerdown", retry); // browsers refuse sound
    window.addEventListener("keydown", retry); //     before the first gesture
    document.addEventListener("visibilitychange", retry);
  }

  play(url: string | null) {
    this.wanted = url;
    this.sync();
  }
  mute(muted: boolean) {
    this.muted = muted;
    this.sync();
  }

  private sync() {
    const url = this.muted || document.hidden ? null : this.wanted;
    const old = this.player;
    if (!url) {
      cancelAnimationFrame(this.fade);
      old?.pause();
      return;
    }
    if (old?.dataset.url === url) {
      if (old.paused) this.start(old);
      return;
    }
    old?.pause(); // stop the old piece before the new one is heard
    const next = new Audio(url);
    next.dataset.url = url;
    next.loop = true;
    this.player = next;
    this.start(next);
  }

  private start(player: HTMLAudioElement) {
    cancelAnimationFrame(this.fade);
    player.volume = 0;
    player.play().then(
      () => {
        // The answer can come late, after the music changed or stopped.
        if (this.player !== player || this.muted || document.hidden)
          return player.pause();
        const from = performance.now();
        const rise = (now: number) => {
          const part = Math.max(0, Math.min((now - from) / 800, 1));
          player.volume = this.volume * part;
          if (part < 1) this.fade = requestAnimationFrame(rise);
        };
        this.fade = requestAnimationFrame(rise);
      },
      () => {}, // refused until a gesture; the listeners try again
    );
  }
}
```

- Make one `Music` for the whole App, outside React, so that screens cannot start a
  second one.
- Offer a visible switch for sound and remember it.
- Keep music clearly below effects and speech. Lower it further while somebody speaks.
- Effects may overlap. Use decoded `AudioBuffer`s for them, because a media element
  starts too late for a hit.
