# Cueprint

**Check whether interface sounds communicate what actually happened.**

Trace feedback from input to confirmed result in games, web apps and desktop tools. The review separates event correctness, audible playback and listener recognition.

[Instructions](SKILL.md) · [Practical guide](GUIDE.md) · [Shop walkthrough](examples/shop.md)

## Install

```sh
npx skills add raze-raptor/cueprint
```

Alternatively, copy the entire repository into the agent’s skills directory as `cueprint`. Keep the guide and examples beside `SKILL.md`.

## Example prompts

> Check whether a delayed reward plays the success sound twice after a reconnect.

> Review offline saving. Distinguish a queued change from a confirmed sync and test with audio muted.

## Local exercise

Run the optional listening exercise with Python 3. Play the six numbered files before opening the answer key. The generated tones demonstrate the method. Real recognition tests require listeners and application audio.

From the repository root run

```sh
python scripts/listen.py listening-test
```

## Reuse

[Zlib licence](LICENSE). Commercial use and redistribution are allowed. Keep the notice, mark modified sources and credit the original authors accurately.
