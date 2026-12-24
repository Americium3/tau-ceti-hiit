# Tau Ceti HIIT

Home workouts in one page: a week of interval runs and strength days, a runner
who shows every movement, the muscles it trains, music to train to, and a pass
to climb. English and Chinese. The look nods to Marathon (2026).

![An exercise on a wide screen](docs/workout.jpg)

`index.html` is the whole app. There is nothing to build and nothing to
install. Opened on its own it works and keeps its log in that browser only.
Why it looks, sounds and moves the way it does is in [DESIGN.md](DESIGN.md).

## Two homes

The app is used in two places, and this repository is the source of both:

- **On the PC, in Atrium.** Its hub serves the page at
  `http://127.0.0.1:8769/tauceti/` and keeps the training log with
  `tauceti.py`. Atrium holds a copy of both files.
- **On the phone, as the owner's private Claude artifact.** That is the same
  `index.html`.

`HOME`, near the top of the page's script, says which home it is in.

## After a change

1. `python tests/test_tauceti.py`
2. In Atrium, `python scripts/tauceti_pull.py <this checkout>` takes over the
   page and `tauceti.py` and notes which commit they came from. Never edit the
   copies there: a test in Atrium compares them with that note.
3. Update the artifact with `index.html`, under the same link and with its
   database left alone. The training log of the phone lives in it.

Steps 2 and 3 go together, or the two homes drift apart.

## The training log

Each home keeps a whole copy of the log, and copies are only ever merged:
sessions, opened caches and feats are unions, a counter keeps its larger
value, and what is worn comes from the side that changed last. The rules are
the page's `psClean` and `psMerge`, ported in `tauceti.py`, and
`tests/test_tauceti.py` runs both over the same logs. No route replaces the
log or takes anything out of it.

- On the PC the log is `state/tauceti/state.json` in Atrium's folder, which Git
  ignores. Each day's first state is kept in `state/tauceti/backup/` for 60
  days, and a log that does not parse is set aside and the newest backup read.
- The page keeps a copy in the browser too, so a hub that is down costs
  nothing: it merges when the hub is back.

The saved keys in the browser (`qhiit.*`) carry the app's first name, Quiet
HIIT. Renaming them would orphan what a browser already holds.

**No training data belongs in this repository.** `.gitignore` keeps `state/`
out.

## Sync

The hub cannot reach the artifact: it is private to the owner's Claude
account, and no key to that account is kept in Atrium. The artifact's frame
cannot reach this PC either. So the owner carries the log across with the
app's Sync button, and nothing runs in between:

1. Sync, in the app on the PC, opens the artifact in a new tab. When this PC
   has something the phone lacks, its log is also put on the clipboard and
   the artifact asks for one Ctrl+V.
2. The artifact merges, saves, and shows one link, "Send to Atrium". It
   opens the app here again with the phone's log in the address, and the hub
   merges that.

The link carries a code made for that one Sync, so no other page can bring
sessions in, and a hash of everything the phone holds, so "in step" is
checked and never assumed. Until the owner syncs, the bell knows only about
the sessions done or brought in here.

The button needs the artifact's address, one line in
`state/tauceti/phone-link.txt` (`https://claude.ai/artifact/...`). It is the
owner's own, so it is not in the repository; without it there is no button.
A scheduled Claude task did this job for one evening. It opened a session
every hour, and the owner had it removed: do not bring it back.

## Sounds

The ten sounds are made in the page, and there is no recording among them. The
block between `foley:begin` and `foley:end` in the page's script works out a
bar of metal or wood under a soft mallet, and `THINGS` in it lists the ten:
which notes, how long they ring, how loud. Why there are so few is in
DESIGN.md. `SND`, just below, says which one marks which moment.

That block touches no DOM and no WebAudio, so it can be run and measured
without a browser:

```
FOLEY.make('go')                // two channels: [Float32Array, Float32Array]
FOLEY.make('rest', 'sp03')      // the same under a sound pack
```

On an iPhone, sound that a page makes with WebAudio counts as ringer sound:
Silent Mode mutes it, while the spoken voice goes its own way and is heard.
So the page plays a second of silence in a loop through an audio element,
which makes everything it plays count as media (`MEDIA`, above `SND`).
`navigator.audioSession` would do it in one line, but WebKit ignores that in
the frame the phone version runs in. Media stops music from other apps, so
Settings has a switch for it, on iPhones only. A cue asked for while the sound
is still starting waits up to a second, and when sound does not start at all
the page says so, with a button to try again.

## Music

The music of a workout is made in the page too. Between `score:begin` and
`score:end` stand five tracks, written out as notes, and the instruments that
play them: four for the work, each at its own tempo, and a slow one without
drums for the cool-down. `render` turns one track into five loops (drums, bass,
arpeggio, pads, lead) with an OfflineAudioContext. It works through one track in
a few seconds, off the main thread, and starts when the workout's first screen
opens. `MUS`, right after it, plays the loops: `sync` looks at where the run
stands and changes what has to change, so pausing, skipping and taking up a run
again need no code of their own. Two or three tracks are kept in memory at a
time, and a phone makes them at 32 kHz to save space. Music has its own switch
and its own volume in Settings, a button on the workout screen, and the M key.

    score().render('vector', 'D', 44100)   // in a browser: the drums of one track

## Muscles

Which muscles an exercise trains is one table, `MOF`: the main ones, then the
ones that help, as numbers into `MNAME`. The same table paints the figure, the
small body beside each exercise and the map after the run. The shapes of the
muscles are drawn by the figure's shader (`MUSG`), measured on the body at rest,
so they follow the skin as it moves.

## The figure

The figure is a human body, drawn live in WebGL2. Everything about it stands
between `figure:begin` and `figure:end`: `BODY` is the mesh, its bones and how
each point follows them; `MOVE` holds the key poses of every exercise and
victory pose; `GLB` is the one drawing surface that all figures on the page
share. A pose names places and angles. A foot or hand that is given a place
stays there while the rest of the body moves, and the knee or elbow follows
from that. The body is made from MakeHuman's base mesh, which is in the public
domain (CC0); `scripts/body.py` builds it and says where its files
come from. Two tests watch over it: one compares its proportions with a man's,
the other plays every movement and looks for slipping feet, joints past their
limits, jumps, and knees that do not bend. Without WebGL2 the older flat
drawing stands in, on the same bones.

## The opening film

The film at the start uses that same body. `shell:begin` to `shell:end` holds
the shaders, `inkDraw` the printed marks, `REEL` the film's own poses, and
`SHOW` its three shots and their timing, which `intro` in `THINGS` is cut to:
change one and change the other (a test checks the cuts). Without WebGL2 a
still opening plays.

## Fonts

The typefaces come from Google Fonts, in both homes. Without the internet the
page falls back to the system's.

## Tests

    python tests/test_tauceti.py

Needs Python 3.11 or newer and Node, and no packages. The tests merge made-up
logs in the page and in `tauceti.py` and compare the results, listen to every
cue, follow the music through a run, and play every movement to look for
slipping feet and joints past their limits.
