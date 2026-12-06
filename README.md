# Vigil rankings

Boss kill rankings for Aion 2, made from the dungeon bosses Vigil users kill. Vigil downloads
them from here. A server writes these files, so changes made by hand are overwritten.

- `latest.json` lists every file with its SHA-256 and is signed (Ed25519). Vigil ignores anything
  that doesn't match.
- `ranks/<boss>.json.gz` has one boss each: DPS by class at every percentile, the top 20 of each
  class, and the fastest kills.

## Privacy

Vigil sends each boss you kill in a dungeon to these rankings. Your character's name and server are
shown unless you take your name off.

**What is sent, for a boss kill:** the boss, the dungeon, when it started, how long it took and the
boss's health. For each player in the party: character name, server, class, combat power and damage
to the boss. Also which of them is you, a random ID made on your PC, and your Vigil version.

**What is never sent:** chat, recordings, skills, or anything about your game account.

**What is shown here:** everyone in the party is ranked, but only characters played with Vigil are
named. The names of the others are kept on the rankings server and not published.

**Taking your name off:** in Vigil, open Rankings, then Privacy, and turn off "Show my name". Your
kills stay ranked, without a name, from the next update (within the hour). This repository's history
keeps older versions of these files, so a name that was shown can still be found there.
