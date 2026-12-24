# Recorded samples (CC0)

The Music Studio's **CC0 samples** option plays recorded sounds instead of synthesized ones where they fit. Every file in `public/samples/` comes from a source released under **Creative Commons Zero 1.0 Universal (CC0-1.0)**, a public-domain dedication: free for any use, commercial included, with no attribution required. Each source below has the CC0 license file in its own repository. No file from any other source is used.

| Source | What we use | Repository | License file |
|---|---|---|---|
| Fugue State Audio, via the Stargate DAW sample pack | 5 electronic drum kits (Dist, SDB, Synth, X0X One, X0X Two): kicks, snares, claps, closed and open hats, toms, crashes, percussion | https://github.com/stargatedaw/stargate-sample-pack (folder `stargate-sample-pack/fugue-state-audio/drums`; its readme: "completely free, public domain sounds") | https://github.com/stargatedaw/stargate-sample-pack/blob/main/LICENSE (CC0 1.0) |
| Stargate DAW team, via the Stargate DAW sample pack | 5 kicks, 2 hats | same repository, folder `stargate-sample-pack/stargate` | same (CC0 1.0) |
| Karoryfer Samples (Big Rusty Drums, Unruly Drums, Swirly Drums), via the Stargate DAW sample pack | Acoustic kit: 3 kicks, 3 snares, closed, tight and open hat, 3 toms, crash, frame drum, jingle drum, wood knock | same repository, folder `stargate-sample-pack/karoryfer`; originals: https://github.com/sfzinstruments/karoryfer.big-rusty-drums, https://github.com/sfzinstruments/karoryfer.unruly-drums, https://github.com/sfzinstruments/karoryfer.swirly-drums | CC0 1.0 in the pack and in each original repository |
| Karoryfer Samples, Black And Blue Basses | Electric bass, "darkblack" fingered, mf, 9 notes (C1 to C3) | https://github.com/sfzinstruments/karoryfer.black-and-blue-basses | https://github.com/sfzinstruments/karoryfer.black-and-blue-basses/blob/master/license (CC0 1.0) |
| Versilian Studios, Versilian Community Sample Library (VCSL) | Upright Piano (Yamaha), sustain, medium velocity, C and G from C3 to G6 (8 notes) | https://github.com/sgossner/VCSL (folder `Chordophones/Zithers/Upright Piano, Yamaha`) | https://github.com/sgossner/VCSL/blob/master/LICENSE (CC0 1.0) |
| same (VCSL) | Grand Piano (Kawai), sustain, velocity layer 2 (soft), C and F# from C2 to F#6 (10 notes) | same repository, folder `Chordophones/Zithers/Grand Piano, Kawai/Sustains` | same (CC0 1.0) |
| same (VCSL) | FM electric piano (Yamaha TX81Z "FM Piano"), velocity layer 2, C, E and G# from C2 to C6 (13 notes) | same repository, folder `Electrophones/TX81Z/FM Piano` | same (CC0 1.0) |
| same (VCSL) | Vibraphone, soft mallets, velocity layer 1, F3 to E6 (11 notes) | same repository, folder `Idiophones/Struck Idiophones/Vibraphone/Soft Mallets` | same (CC0 1.0) |
| same (VCSL) | Kalimba (Kenya), 10 tines, B3 to A5 | same repository, folder `Idiophones/Plucked Idiophones/Kalimba, Kenya` | same (CC0 1.0) |
| same (VCSL) | Tenor saxophone, non-vibrato, velocity layer 2, G#2 to C6 (11 notes) | same repository, folder `Aerophones/Reed Aerophones/Tenor Saxophone/Non-Vibrato` | same (CC0 1.0) |

Deliberately **not** used: the `freesound` and `microlag` folders of the Stargate DAW sample pack (their licenses are stated only for the folder as a whole, not per file).

Processing (done once, when the files were added): mixed to mono, resampled to 44.1 kHz, 16-bit, silence trimmed, length capped with a short fade-out, peak-normalized. The pitch of each pitched file and the body pitch of kicks and toms were measured and stored in `src/app/audio/samples/sample-library.ts`. Retrieved 2026-12-15.

Note names above are the real pitches. Most VCSL acoustic instruments name their files one octave lower (a file called `C4` sounds as C5); the measured pitch is what is stored. VCSL readme: "This collection is under a Creative Commons 0 license" (no attribution or other terms). VCSL files added 2026-12-16.
