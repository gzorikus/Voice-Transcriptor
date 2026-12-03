# Solo — the contract as it stands

Solo keeps only the owner's voice and withholds the rest. This file is the
contract the code is checked against; the design that came before it — three
settings slots with a six-second press, a room-derived scale, hand-picked
threshold pairs — is kept in `docs/archive/SOLO_FIRST_DESIGN.md` for the record
and is **not** a description of what runs. Read it as history, never as spec.

## 1. What Solo promises

1.1 **Only the owner's voice reaches the provider.** A window that is not his is
zeroed in the forwarded copy; the take on disk keeps every byte, and the byte
count stands.
1.2 **The take is untouched.** Solo never edits, trims or re-encodes a
recording. What it refused is still there, and History still has it.
1.3 **A refusal is never silent.** The pane says what was withheld and how much.
1.4 **Off is no object at all** — not a filter that copies. With Solo off the
receive loop runs exactly the bytes it always ran.
1.5 **No API call, no cost, no text.** The decision is a cosine between
embeddings computed here.
1.6 **Nothing is inferred about a person.** A track is created by an act of the
owner's, and by nothing else.
1.7 **The transcript is built from the forwarded copy.** 1.2 keeps the room in
the take, so the take is never what a repair pass decodes: the finalize-time
recovery reads the gate's own output, and a stop that never received an
envelope delivers the gated live reading instead of re-transcribing the saved
audio. Zeroing the wire and then restoring the room from disk is the same
failure at one remove.

## 2. How a track is made

2.1 A track comes from **one take**: the owner presses *That is me* while
recording, the press keeps the seconds the gate itself was handed, and a name is
asked straight after. Measured 2026-12-03 on the labelled refs: the same voice
through the take's channel agrees with itself at 0.58–0.65, and a track stored
from a later session scored its own owner at only 0.20–0.22 while an unrelated
voice sat at 0.12–0.16. A stored track is therefore a weak cross-session ruler,
not an identity.
2.2 **Two seconds is the floor** (`CLAIM_MIN_SECONDS`). The button counts them
itself, from the moment the take starts, and says how many it has.
2.3 **Settings records nothing.** Seven rows, one switch and one Remove each. An
empty row says where a track comes from.
2.4 **A full store refuses the save** (409) instead of overwriting a track.
2.5 A track is stored with **the numbers its own take measured**: `self_floor`
(how alike the voice's own windows are) and `level_db` (the level it spoke at).
A track written without them cannot be switched on, so the press never writes
zeros.

## 3. How the gate decides

3.1 **The take's own opening voice is the reference.** The first three judged
windows (about three seconds) become the session owner; every later window is
scored by its cosine to that voice. The take's microphone, room and channel are
the same for the whole recording, which is the one comparison that does not move
between sessions. A manual *That is me* press replaces the opening reference and
outranks it for the rest of the take.
3.2 **The opening must be the enrolled owner.** The mean of those three windows
is read against the cohort of other voices, with the track as the reference
(`_boot_is_owner`): it must sit at z ≥ 0.5 above the average stranger
(`BOOT_MIN_Z`). An opening that sits with the strangers refuses the whole take;
nothing is transcribed rather than the room.
3.3 **A claim needs no opening.** The press can come on the first window, and
the tuner uses the same path with the slot's profile as the claim.
3.4 **Every window is judged.** The session level test is used only to build the
opening reference. Once the take has its opening, no window is skipped as
"silence": a voice across the room is exactly what that level test calls
unvoiced, and skipping it forwarded his whole turn untouched (measured
2026-12-03: 184 of 184 hops kept while the scorer refused him at 0.2–0.3).
3.5 **A hop in a refused window is zeroed whether or not the level test calls it
voiced.** Zeroing room tone costs nothing; forwarding a refused turn costs the
feature.
3.6 **The split looks at six seconds, not a minute.** A minute kept the owner in
the buffer after he stopped and judged a stranger's whole turn against a room
that no longer held him. Twelve windows re-form within a turn; the split is
anchored to the opening voice.
3.7 **The thresholds are the measured cosine pair** (`open 0.50`, `close 0.42`
by default; a hand-tuned pair still wins). The cohort is not a per-window ruler:
read that way it put the owner at −0.22 and a stranger at +0.24, and a take
closed on its own owner.

## 4. Measured, on this desk

4.1 Cross-session identity is weak on every model shipped here: on the seven
labelled refs the equal-error rate of a stored-track comparison was 18–23%
(CAM++ zh_en advanced, WeSpeaker CAM++/ResNet34, ERes2Net, TitaNet). The stored
profile scored its own owner at 0.20–0.22 and an unrelated voice at 0.12–0.16.
A hard per-window threshold cannot be made from that.
4.2 The opening-voice check does separate them: on the same refs the owner's
opening sat at z 0.65–1.37 against the track and every other voice at −0.11 to
−0.70.
4.3 A labelled two-voice mixture (22.8 s of the owner, 15.9 s of the other,
repeated) through the live gate: the owner kept 85.7% and 88.2% of his audio,
the other voice 9.4% and 6.7%. What leaks is the opening lookahead of a turn;
what is cut is the owner's quietest windows.
4.4 These numbers move with the microphone and the room. They are the record of
one desk on one day, not constants: measure again before trusting them
elsewhere.
