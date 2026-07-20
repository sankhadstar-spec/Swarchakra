# Swarchakra
Overview

Swarchakra ("swar" = note, "chakra" = wheel) is a single-file, zero-build, browser-based real-time chord progression engine for music practice. Every note is a real recorded instrument — piano, harmonium, guitar, orchestral strings, winds — repitched live via sample playback, not synthesized waveforms. No MIDI-sounding oscillators anywhere in the signal chain.

Pick a key, a genre, and an instrument, and the engine plays that genre's chord progression live, in real time, in any key, at any tempo — with a real bass line and a real sampled drum kit underneath, mixed independently.

Features
🎹 20 real sampled instruments — piano, harmonium, organ, acoustic/nylon/electric guitar, harp, violin, cello, contrabass, flute, clarinet, saxophone, bassoon, trumpet, trombone, french horn, tuba, xylophone, electric bass
🎼 22 genre progressions — Pop, Jazz, Blues, Neo Soul, Gospel, Rock, Country, Funk, Metal, Latin/Flamenco, Ambient, Cinematic, LoFi, plus a dedicated Indian section: Bollywood (Modern & Retro), Sufi/Qawwali, Ghazal, Rabindra Sangeet, Baul/Folk, Devotional/Bhajan, and a tanpura-style Classical Drone
✏️ Custom progression builder — 4 editable scale-degree slots for building your own changes
🎛️ 3-channel mixer — Lead/Chords, Bass, and Drums, each with independent volume and mute, routed through separate Tone.js gain nodes
🥁 Real sampled drum kit — WebAudioFont (JCLive soundfont), genre-matched grooves
🌧️ Studio ambience — real field recordings (rain, cafe, fireside, temple bells, concert crowd) looping quietly underneath, sourced from Wikimedia Commons
🎯 Chord wheel visualization — the 12-tone circle lights up live as chords change, root always anchored
🎚️ Sustained / pulse / arpeggio playing styles, full BPM range (40–220), any of the 12 keys
Technology Stack
Frontend: Vanilla HTML/CSS/JS — no framework, no build step, no npm install
Audio engine: Tone.js (Tone.Sampler, Tone.Loop, Tone.Transport)
Instrument samples: tonejs-instruments — real multi-sampled recordings, loaded via jsDelivr CDN
Drum samples: WebAudioFont — real recorded percussion (JCLive soundfont)
Ambience: Wikimedia Commons field recordings, played via plain <audio> elements
Fonts: Fraunces (display), IBM Plex Mono / IBM Plex Sans (UI) via Google Fonts CDN
