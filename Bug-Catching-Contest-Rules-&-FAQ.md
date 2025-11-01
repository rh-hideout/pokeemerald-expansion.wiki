# 🐛 `pokeemerald-expansion` Bug Catching Contest

![](https://files.catbox.moe/x3uton.png)

Help us squash bugs in `pokeemerald-expansion` and climb the leaderboard to earn points and prizes! The top bug hunters will be crowned champions and get exclusive Discord roles to show off.

**Dates**: The Bug Catching Contest starts at midnight UTC on [Oct 6 2025](https://www.timeanddate.com/countdown/generic?p0=1440&iso=20251006T00&csz=1) and ends at midnight UTC on [Dec 1 2025](https://www.timeanddate.com/countdown/generic?iso=20251201T00&p0=1440).

---

![## Earning Points](https://files.catbox.moe/ro3ye7.png)

You’ll earn points by participating in one of three ways:

### ✅ Confirm a Bug (1 point)

Check [unconfirmed issues](https://github.com/rh-hideout/pokeemerald-expansion/issues?q=sort%3Aupdated-desc+is%3Aopen+label%3A%22status%3A+unconfirmed%22) on GitHub. If the bug is real (or not), reply to the issue with:

* [Reproduction steps](https://github.com/rh-hideout/pokeemerald-expansion/wiki/Bug-Catching-Contest-Rules-&-FAQ#what-are-reproduction-steps)
* A [video](https://github.com/rh-hideout/pokeemerald-expansion/wiki/Bug-Catching-Contest-Rules-&-FAQ#what-videos-need-to-be-provided)

**Log it:** Send `/submit` in the [RHH Discord](https://discord.gg/36Vns8hbPv). Fill in `Confirm` as the type, and the bot will ask for a link to your GitHub comment.

---

### 🐞 Discover a Bug (2 points)

Find a bug that hasn’t been reported yet? [Open a new GitHub issue](https://rh-hideout.github.io/pokeemerald-expansion/CONTRIBUTING.html#bug-reports) with:

* [Reproduction steps](https://github.com/rh-hideout/pokeemerald-expansion/wiki/Bug-Catching-Contest-Rules-&-FAQ#what-are-reproduction-steps)
* A [video](https://github.com/rh-hideout/pokeemerald-expansion/wiki/Bug-Catching-Contest-Rules-&-FAQ#what-videos-need-to-be-provided)

**Log it:** Send `/submit` in the [RHH Discord](https://discord.gg/36Vns8hbPv). Fill in `Discover` as the type, and the bot will ask for the link to your issue.

---

### 🔧 Solve a Bug (5 points)

Fix a bug by [submitting a pull request](https://rh-hideout.github.io/pokeemerald-expansion/CONTRIBUTING.html#pull-requests) that resolves the issue. Be sure to include EITHER:

* A [test](https://github.com/rh-hideout/pokeemerald-expansion/blob/master/docs/tutorials/how_to_testing_system.md) showing confirming that the behaviour now works properly in the PR (preferred if possible)
* A [video](https://github.com/rh-hideout/pokeemerald-expansion/wiki/Bug-Catching-Contest-Rules-&-FAQ#what-videos-need-to-be-provided) showing that the bug is no longer present

**Log it:** Send `/submit` in the [RHH Discord](https://discord.gg/36Vns8hbPv). Fill in `Solve` as the type, and the bot will ask for the link to your pull request.

---

![## Prizes](https://files.catbox.moe/nq0cnb.png)

Top earners receive a custom Discord role (with your choice of hex color) AND get to add a new bug themed emoji of their choice to the RHH Discord server!

* **Bug Maniac:** Most points overall
* **Top Solver:** Most bugs fixed
* **Top Discoverer:** Most bugs found
* **Top Confirmer:** Most bugs confirmed

## Tiebreakers

1. Bug Maniac is awarded first, based on whomever has the most points overall. 
2. Top Solver is awarded next, based on the number of bugs fixed. If this person has already won a title, it goes to the next person, and so on. 
3. Top Discoverer is awarded next, based on the number of bugs fixed. If this person has already won a title, it goes to the next person, and so on. 
4. Top co is awarded next, based on the number of bugs fixed. If this person has already won a title, it goes to the next person, and so on. 

If someone wins multiple categories, the extra title(s) pass to the next highest scorer.

---

![## Leaderboard](https://files.catbox.moe/nyv7cp.png)

See the current top earners in each category by sending `/leaderboard` in the [RHH Discord](https://discord.gg/36Vns8hbPv). You can also check the [`#contest-info-leaderboard`](https://discord.com/channels/419213663107416084/1386765701590814842) channel, which will update every few minutes.

---

![## Rules](https://files.catbox.moe/burteu.png)

1. Only logged actions using the bot will award points.
2. Only actions during the contest period will award points.
3. No cheating or gaming the system. Play fair or get disqualified. This includes intentionally adding bugs just to fix them later.
4. Each action can only be claimed by one person - the first to log it.
5. Disqualified users lose all points.

---

![## FAQ](https://files.catbox.moe/sgw6xj.png)

### What counts as bug?

* Code that’s meant to do something, but doesn’t.
    * Example: AI is programmed to switch but doesn’t do so
    * Example: Day / Night system is programmed to tint NPC sprites but isn't, etc.).
* Invalid actions.
    * Example: AI using all moves while Choice-locked
    * Example: DexNav allowing Pokemon that don't exist on the route
* Clearly broken or unintended behavior.
    * Example: AI spams Sunny Day every turn
    * Example:  the screen turns rainbow when opening the bag
* Improving poor AI behaviour does not count as fixing a bug, it is making a new feature.

### What are reproduction steps?
The provided reproduction steps must answer the following:

> What **exact** steps can somebody else follow in order to recreate the issue on their own?
> 
> What behavior was originally expected? What behavior occured instead?

If these steps cannot answer these, then they do not count.

### What videos need to be provided?
A video of a bug occuring must show a recording of the reproduction steps being followed, followed by the bug occuring on screen.

### Can I confirm a bug I discovered?

No. Each action is worth points only once, and only one person can claim it.

### Can I fix someone else’s discovered bug?

Yes! Discovery and fixing are separate actions.

### Do PRs have to be merged to count?

No, but if your PR doesn’t actually fix the bug, your points will be revoked.

### Can I fix multiple bugs in one PR?

Yes, but you must clearly show and explain each fix.

### What about bugs in upstream repos?

Those don't count. 

### Do I have to be in the [RHH Discord](https://discord.gg/36Vns8hbPv) to recieve points?

Yes.

### Where can I go with questions / comments / concerns / complaints?

The [#contest-discussion channel](https://discord.com/channels/419213663107416084/1386765737573613919) in the [RHH Discord](https://discord.gg/36Vns8hbPv).