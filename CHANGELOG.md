# Changelog

## 1.0.4
- Supports WoW: Forever 1.60.1 and 1.60.2.

## 1.0.3
- FrostSuite library r7: on WoW: Forever, where the client reports no realm name, the "Hide until I learn" choice is now saved per character name. Choices saved before Nov 19 are asked once more, and characters with the same name on different realms share the choice.
- KennyShared 2.0.1: settings load safely after going back to an older version of the addon; saved data from a newer version no longer causes a Lua error on login.

## 1.0.2

- Verify Frost Nova ownership before using its target aura, clear unverified cast state when spell events become hidden, and keep repeated previews independent.

## 1.0.1 (Nov 20, 2026)

- Layout fixes (FrostSuite-1.0 r4, shared by the suite): a status too long to sit beside the title moves to its own line instead of running into it, and box heights fit their text.
- Low-level Mages (FrostSuite-1.0 r6, shared by the suite): until you have Frost Nova and Blizzard the box shows one calm line, e.g. `Learn Frost Nova at level 10`, with a small **Hide until I learn** button (saved per character). It steps aside in combat and comes back by itself as soon as you learn them (checked when you learn a spell, level up, change talents or leave combat).

## 1.0.0 (Nov 20, 2026)

First release, part of the Frost Suite.

- Flashes `HOLD THE WEATHER!` when you start channelling Blizzard while your own Frost Nova may still be holding (Blizzard
  breaks Frost Nova since the Nov 13, 2026 hotfix). The warning clears when you stop the channel or the Nova window ends.
- The Nova window comes from the Frost Nova root on your target when the game lets addons read it, otherwise from your own
  Frost Nova cast plus its 8-second duration from the game's data. Nova can break early from damage, so the box says
  "Nova up" (it may still be up), never a countdown.
- If the game hides your casts, the box says `can't see your casts here` and chat says it once; if only your Frost Nova is hidden, it says `can't see your Frost Nova here`. It never warns on a guess.
- `/frost weather test` shows the warning out of combat; `/frost weather sound on|off`; `/frost weather debug`.
- Docks with the other Frost Suite boxes (one column, one padlock, one glow at a time; this warning has top priority).
