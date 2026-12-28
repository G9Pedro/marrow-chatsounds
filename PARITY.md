# Parity with Chat Sounds

Upstream: [AlurienFlame/Chatsounds](https://github.com/AlurienFlame/Chatsounds), branch `26.2`, commit
`66b6a5fbe823b5d5067ec07ad9711ad07c547868`, MIT.

## Features and options

| Upstream | Here |
|---|---|
| A sound for each new chat line | same, from the chat line hook |
| Join, leave, death, private, advancement and message kinds, told apart by translation key | same keys, same order |
| A line without a translation key plays the message sound | same. A failed command has a key of its own and plays it too |
| Defaults: barrel open and close 1.0/1.0, bell 1.0 at pitch 0.1, cartographer 1.0/1.0, experience orb 1.0/1.0, item pickup 0.3/0.3 | same |
| `enabled`, `volume`, `pitch`, `sound` for each kind | same, keys `<kind>.<name>` |
| Sound in the players category, not positional | same |
| Cloth Config screen | the mod's config button |
| Dropdown of all sound ids, error for an unknown one | a text box. An unknown id is silent |

## Differences

| Upstream | Here | Why |
|---|---|---|
| A switched off kind plays the message sound | silent | off should be off |
| Volume and pitch are free numbers | 0 to 1 and 0 to 2 | the game limits them there anyway |
| Unknown keys are printed to the log | not logged | |
| Labels "Enabled", "Volume" under headings | "Join messages: Enabled" and so on | the screen is one list |

## Better than the original

| What | Proof |
|---|---|
| Off means off | upstream `ChatsoundsMixin.java` falls through its `else if` chain and its last branch does not ask `message.enabled`; test `a switched off kind is silent and does not fall back to the message sound` |
