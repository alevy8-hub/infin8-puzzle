# iNFiN8 Puzzle share text variations

Used by Share…, Share image…, Copy link, and the panel preview in both the subscriber and free builds.

Layout (line breaks are exact):

```
{HOOK}[ {EMOJI}]

{REASON}

{ENDING}
djalevy8.com/free
```

The link is always last, with no `https://` and no seed. The emoji sits on the hook line when one is chosen; sometimes the hook stands alone.

Combinations are picked at random. The last 8 full combinations are stored in localStorage (`infin8-puzzle-share-combos-v1`, or `infin8-puzzle-free-share-combos-v1` in the free build) so the same post is not reused back to back. One combination is chosen when the share panel opens and is reused for every button in that panel.

Hook and reason pairs that repeat the same idea are excluded (shared wording such as “calculator”, “focus”, “60 seconds”, “minute”, “head”, “brain”, “cheat”, “symbol”, or “train”). For example, the hook “One puzzle. No calculator.” will not be paired with “No calculator. Just your brain.”

Total combinations: **2,608** (163 allowed hook/reason pairs × 4 endings × 4 emoji choices, including none). Without the overlap filter this would have been 2,880.

## Hooks (15)

1. Most people get this wrong on the first try.
2. Looks easy. It's not.
3. Only a few get this on the first try.
4. Try this one without a calculator.
5. This one looks simple until you try it.
6. Can you solve it?
7. One puzzle. No calculator.
8. See if you can work this out.
9. A quick puzzle when you have a minute.
10. Work this out in your head.
11. This one's trickier than it looks.
12. Take a minute and try this.
13. A symbol puzzle from iNFiN8.
14. Your turn. What's the answer?
15. Try this in your head first.

Lines 1–3 are the existing hooks.

## Reasons (12)

1. No calculator. Just your brain.
2. Sharpens your focus in 60 seconds.
3. Quick brain training. No cheating.
4. Sixty seconds. No calculator.
5. Do it in your head. That's the point.
6. Brain training you can do in a minute.
7. No calculator. No shortcuts.
8. A 60-second focus break.
9. Short enough to try right now.
10. Just you, the symbols, and your head.
11. Train your focus. No calculator needed.
12. One minute. No cheating.

Lines 1–3 are the existing reasons.

## Endings (4)

1. Nothing to lose. Everything to gain.
2. Nothing to lose. It's free.
3. Free to try. Nothing to lose.
4. No cost. Just a puzzle.

Line 1 is the original ending.

## Emoji (4)

1. 🧩
2. 🧠
3. 💡
4. _(none)_
