# Chat Sounds (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Chat Sounds in the game](./docs/cover.webp)
<!-- /pictures -->

A sound for every new chat line, with its own sound for joins, leaves, deaths, private messages and advancements.
For Minecraft `26.4.1` with [Marrow](https://marrowmc.com), written in Blood. Client only: it works on any server.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [AlurienFlame/Chatsounds](https://github.com/AlurienFlame/Chatsounds) (branch `26.2`, commit
> `66b6a5fbe823b5d5067ec07ad9711ad07c547868`, MIT). It is not made by, endorsed by, or affiliated with the upstream
> authors or Mojang Studios. It was written new in Blood after the behaviour of the upstream mod.

## Settings

For each of the six kinds of message: on or off, volume (0 to 1), pitch (0 to 2) and a sound id, such as
`minecraft:block.note_block.pling`. Open them with the mod's config button.

The kind is read from the translation key of the line, so it works in every language. A line typed by a server or a
mod has no key and plays the message sound.

## Better than the original

- **Off means off.** In the original a switched off kind still plays the message sound, even with the message sound
  switched off too.

[`PARITY.md`](./PARITY.md) has the full comparison.

## Install

In the Marrow launcher, or `marrow add chatsounds`.

## Status

Its in-game test, [`tests/e2e/chatsounds.json`](./tests/e2e/chatsounds.json), passes in the real Minecraft 26.4.1.

Tested with the Marrow test host, a short fuzz run and Minecraft 26.4.1, where the subtitles show which sound plays for each kind of chat line and that a switched off kind is silent. The test cannot hear the sounds, so volume and pitch are unchecked, as is the settings screen.

```
marrow test .
```

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream files: MIT ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
