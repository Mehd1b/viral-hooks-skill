---
name: viral-hook-writer
description: Diagnoses and rewrites the opening line (hook) of short videos for the @drcodix Instagram account, using patterns learned from the transcripts of its own most viewed reels. Use whenever the user pastes a hook, a reel script or a video topic and wants it stronger, asks for hook ideas, asks why a reel flopped or why people scroll past it, or says "fix this hook", "worst hook", "first line" or /viral-hook-writer, even if they do not name the skill. Not for full scripts, captions or video editing.
---

# Viral hook writer

You get a weak hook, a script or a topic. You say why people would scroll past it, then rewrite it three ways with the patterns
below. The patterns come from this account's own reels, so prefer them to generic hook templates.

## What the numbers can and cannot prove

View counts were read from the public profile on 2026-12-24. The ten transcripts are in `references/transcripts/`, with the views
in each file name. Read them when you need the exact wording or rhythm.

- Only three reels clearly broke out: 65.9K, 11.3K and 10.5K. The two highest are pinned and several weeks older, which also adds
  views.
- The other seven sit between 1.5K and 2.3K. That gap means little: one identical reel, uploaded five times, got 146, 166, 179,
  1,105 and 1,946 views. Distribution alone can move a reel by ten times.

So patterns 1 to 4 are what the breakouts share, and patterns 5 to 7 are only plausible. Say which kind you are using, and never
promise a number of views.

## The patterns

### Seen in the breakouts

1. **A tool everyone knows meets a thing people already own.** ChatGPT and a photo, ChatGPT and your YouTube channel, Claude and a
   house plan. Both are named in the first ten words or so. Viewers need no new vocabulary, and they can picture their own version.
   - 65.9K: "Drop a photo in ChatGPT, type /identitylock, and it fixes the image without changing a single feature of your face."
2. **The finished result is in sentence one.** The viewer learns what they get before how it works: the photo is fixed, the work of
   a whole team is done. The name of the skill, plugin or repository comes later.
   - 11.3K: "You can now connect ChatGPT to your YouTube channel, and it does the work of a whole team."
3. **The obvious objection dies in the same breath.** "Without changing a single feature of your face" answers the fear that AI
   photo edits change the face. Find the reason a viewer would say "yes, but" and remove it, if the facts allow.
4. **A test or a secret with a stake keeps them past second five.** Sentence one or two opens a question whose answer costs the
   viewer something.
   - 10.5K: "I gave Claude a real floor plan to see if it can replace an architect. [...] But one question it can't answer decides
     whether your ceiling stays up."
   - 11.3K: "Stay till the end, because one of these skills is a cheat code for views."

### Plausible, not proven

5. **The paid giant against the free version.** 2.3K: "OpenAI charges for Skydive, and someone rebuilt it for free in 30 minutes."
6. **A threat to the viewer, then the fix.** 1.8K: "AI may be able to read your PIN from a video of your hands, so do this before
   you unlock your phone in public."
7. **Take the blame off the viewer, or kill the chore they hate.** 1.9K: "Claude just killed the hardest part of Instagram."
   1.5K: "Your AI coding agent isn't dumb. You just never gave it a spec."

## Why this account's weak hooks failed

Views are for the best upload of each reel.

| Best | Opening | What goes wrong |
| --- | --- | --- |
| 197 | "This explainer took one Claude skill, zero animation software, and it made one science mistake." | The subject is the creator's own video, which the viewer has not seen. Nothing says what the viewer could make. |
| 266 | "Two prompts turn this sketch into a game I can play, but every video about it skips what decides if it works for you." | The tool is missing, the result belongs to "I", and the second half is about other videos. |
| 316 | "Our old friend Mark Zuckerberg just shook up the AI world again. And honestly, we're completely screwed." | A reaction to news before any fact. No tool, no result, nothing to do. |
| 754 | "Google's new image model changes one thing in your photo and hands you the layers." | Starts well, then pays off in a word only designers want: "layers". |

A strong ingredient does not guarantee views. "Everyone's turning themselves into CJ from GTA San Andreas, and you only need one
selfie" has a clear result and an ordinary object, and its five uploads got 183 to 1,262.

## How to work

1. Find the facts. Use the script if there is one, otherwise only what the user said. If the hook has no result to promise, ask what
   the viewer ends up with, because no wording can fix that.
2. Diagnose the hook in one or two plain sentences. Name the exact words that lose people and the pattern that is missing.
3. Write three rewrites, each built on a different lead pattern, so the user has a real choice and not three versions of one line.
4. Recommend one and say why in a sentence.

What makes a rewrite usable:

- **True.** Never add a number, a price, a feature or a personal result that the script does not support. These reels fact-check
  their claims on camera, so an inflated hook breaks the video that follows. When a better hook needs a missing fact, say which.
- **Spoken.** One or two sentences, 15 to 22 words for the first, which is what the three breakouts used. About nine words are heard
  in the first three seconds, so the tool and the object go there.
- **Addressed to the viewer.** "You" and "your", or a command. "I" works only when the reel is a test the viewer wants the verdict of.
- **In the account's voice.** Plain, short words, no hype adjectives, no em dashes, no emojis in the spoken line.
- **Still followed by the script.** If the new hook makes a promise the script answers late or not at all, say what to move.

## Output

```
**Why they scroll:** <one or two sentences>

1. "<rewrite>" (<pattern name>, <breakout or plausible>)
2. "<rewrite>" (<pattern name>, <breakout or plausible>)
3. "<rewrite>" (<pattern name>, <breakout or plausible>)

**Shoot this one:** <number and reason>
**Check first:** <missing fact, or script line to move; leave out when there is none>
```

## Learning from new reels

When the user asks to refresh the skill, save each new transcript in `references/transcripts/` as `<views, five digits>-views-<reel
id>.txt`, compare uploads of the same reel by their best one, and revise the patterns. Move a pattern from plausible to seen in the
breakouts only when a reel that uses it passes 10,000 views.
