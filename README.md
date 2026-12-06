# Vigil rankings

Boss kill rankings for Aion 2, made from fights that Vigil users chose to share. Vigil downloads
them from here. A server writes these files, so changes made by hand are overwritten.

- `latest.json` lists every file with its SHA-256 and is signed (Ed25519). Vigil ignores anything
  that doesn't match.
- `ranks/<boss>.json.gz` has one boss each: DPS by class at every percentile, the top 20 of each
  class, and the fastest kills.

## Privacy

Vigil can't share fights yet. This is how it will work once it can. Sharing is off until you turn it on
in Vigil.

**What is sent, for a boss kill:** the boss, the dungeon, when it started, how long it took and the
boss's health. For each player in the party: character name, server, class, combat power and damage
to the boss. Also which of them is you, a random ID made on your PC, and your Vigil version.

**What is never sent:** chat, recordings, skills, or anything about your game account.

**What is shown here:** everyone is ranked, but without a name. A character's name and server appear
only when its owner chose to show them in their own Vigil.

**Removing your data:** "Delete my data" in Vigil removes the fights you sent, and your characters'
names from fights other people sent. If someone else in the party sent the same fight, it stays,
without your name. This repository's history keeps older versions of these files, so a name you
once chose to show can still be found there.
