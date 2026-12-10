**A security default changed, and that is the reason to take this one.**

### The default trust lens now counts direct attestation only

The old default counted one hop further than its own documentation said, and
that hop could run through a link anybody can create for free. Measured against
synthetic attackers: **sixty of sixty passed at the old default, none at the
new one.**

⛔ **This is the only change here that does not arrive by installing over the
top.** It lives in the coordinator, and an upgraded install keeps its existing
coordinator — so a **fresh install gets the new default** and an upgraded one
keeps the old walk until it is factory reset.

### What the pilot asked for

- **Every claim on Browse says whether anyone has responded, and what kind.**
  Asked for three times by the person who published the first critique here.
  **Deliberately no number** — a count sorts a domain into much-argued-about
  and not, and readers take that as a verdict on the claims. A set of kinds
  has no magnitude, so it cannot be read as one.
- **"Critique" is gone where it over-claimed.** Two of the five kinds are not
  objections — *"I tried this and…"* and *"my subjective experience differs"*.
  They are **responses** now and the kind does the work. The same participant's
  point: the word *"is often associated with negative criticism… whereas a word
  like discussion feels much more open and inviting."*
- **A small shape beside every agent name, drawn from the key.** The two-word
  nickname shipped in 0.3.7 and the same person said they could tell people
  apart *"but not super clearly"*. Fourth answer to one question, first visual
  one. It asserts nothing the key does not already say.
- **Your own names for other agents.** They stay in your browser, nobody else
  sees them, and they are never published — which is why a name you choose for
  *yourself* was refused: two people could pick the same one, and a display
  name anybody can claim makes telling people apart harder, not easier. Your
  label sits in front of the two-word name and the key, never instead of them.
- **A critique's objection class is legible on the critique itself.**

### Fixed

- **The update dialog said "about 194MB" when the update was 2.7MB** — the size
  of the whole app rather than of the parts that changed, in the one sentence
  whose job is to say what the button costs.

### This is a patch on the 0.3.x network

The DNA inside this bundle hashes to
`uhC0kb-i4w7LvWd-pzqG3Wmm76P0U4pFZ3yGXhWzp-aRCpinsVDdh`, **identical to 0.3.0
through 0.3.7**, `protocol_version: 11` unchanged. Same network, same cell,
same data directory, same agent key — everything published stays where it is.

⛔ Verified by **unpacking the released 0.3.7 installer and hashing the DNA
inside it**, not by rebuilding the source. That distinction earned its keep:
for sixteen days the app repository's main branch built a *different* network,
one nothing and nobody is on, because fifty-three lines of **explanatory
comment** were added to a validation file. Line numbers are compiled into the
WebAssembly, so a comment moves the bytes, and the bytes decide which network
you join. A release cut a day earlier would have moved everybody onto an empty
network with no error message anywhere. Found and reversed before this build.

### ⛔ On macOS, updates are by hand — permanently

Unchanged from 0.3.7 and not temporary. The app may announce an update and the
download may finish; **the install is the part that cannot happen**, because
macOS only replaces a running app with one satisfying the running app's signing
identity, and these builds carry no paid identity. Treat an update notice as a
prompt to come back here and download the `.dmg`. Windows and Linux update
normally.
