---
name: hongyi-blog
description: Pitch, draft, update or voice-edit Hong Yi’s posts for hongyiii.dev. Use for turning project notes, demos or workflow changes into first-person engineering stories, or checking whether a draft sounds like Hong Yi.
---

# Write with Hong Yi

Paths below start at the site root, three directories up from this skill. Read the target piece and the closest example before writing. A new paragraph from Hong Yi beats a generalization here.

## Separate voice from subject

First name the subject, time window and one question the post answers. Treat “how I write”, “inspiration” and “style reference” as voice only. Extract the rhythm, argument and level of detail; leave the reference’s projects, people, anecdotes, metaphors, assets and links out of the piece unless Hong Yi explicitly asks for them. This applies to the excerpt, cover and ending too. A repo supplied to show how Hong Yi builds and works is a workflow reference. Use it to understand his decisions, not to source product examples, even anonymised ones.

Hong Yi tends to start with a result he found odd, tell us why his original approach made sense, then walk through the test that changed his mind. Let readers form their own expectation before revealing what happened. Follow the short opening with room to explain the decision in first person. The humour usually comes from noticing something he did himself. End on a specific question he still wants answered, not a general lesson.

## Pick the right voice

- **Recent engineering essays (start here):** use [Banana Split’s hill-climbing essay](https://bananasplitlabs.dev/research/fusion-experiments.html) and [edge agents](https://bananasplitlabs.dev/research/edge-agents.html) for structure. These are collective pieces. Adapt the method, not company phrasing: start with the odd result, let the reader try the obvious check, explain why it missed, then own the decision. State an opinion and what would change it. Make the point visible with a small worked example or an annotated figure. Distinguish measured results from illustrations. Prefer plain, conversational English to a string of clever one-liners.
- **Personal reflection:** read Hong Yi’s signed paragraph on p. 39 of `public/assets/blog/UWB_Localization_Mesh/IS313_Final_report.pdf` alongside the test rig on pp. 16–19. Notice how a physical constraint leads to a broader observation about what the team could actually develop in parallel. Use a longer reflective paragraph when it earns its place. Don't assume the whole report is one person's writing or turn the rig into a recurring metaphor.
- **Personal workflow:** read the opening of `_posts/One_Laptop_Many_Agents.md` through the GPU examples. The manually edited opening puts “I only have 18GB ram😩” and “15 TMUX sessions” before the architecture. Find *this* story’s equivalent. What was Hong Yi trying to do, and what got in the way? Don't borrow the RAM joke.
- **Explaining something to another engineer:** read “Before we begin”, “Memory & State” and “TLDR” in `_posts/Building_Agentic_AI.md`. Establish where the opinion came from, walk through an example, let a side note qualify it. The compact input → output at the end does more work than a recap.
- **Team project:** read the opening and demo in `_posts/UWB_Localization_Mesh.md`. Say “we” for shared work. Show what the listener, robot or user actually does before naming the algorithm. Keep the comparison and baseline together. Don't transfer team credit or results to a personal story.

## Turn the evidence into a piece

1. Separate **what happened**, **what Hong Yi thinks about it** and **what remains untested**. Use supplied notes and permitted public sources. Keep dates and source pointers in editorial notes, not a running audit log in the prose. No invented memories, reactions, quotes, productivity numbers or claims that a test is the daily workflow. Ask one specific question if the missing personal detail changes the story.
2. **Pitch:** give the strongest working title, a few opening lines, one thing the reader can inspect and where the piece fits. Stop there for an ideas-only request. **Update:** compare the old claim with dated evidence. Preserve a true historical account; prefer a dated note and a link to the follow-up. **Draft:** follow one example from annoyance through decision to result. **Voice edit:** show the smallest before/after that fixes the mismatch, keeping the author's facts and phrasing intact.
3. Write like you're showing a friend the screen. Use “I” for a choice, “eg.” or a small list when it saves explanation, a parenthesis if there's a genuine aside. Let a longer technical explanation sit between short, plain observations. Keep the author’s directness without imitating shorthand from chat. Don't manufacture typos, sprinkle emojis, or force every paragraph into a punchline. Cut generic intros, tool inventories and section-ending morals.
4. Check every example against the subject. Cut project detours, accounts of researching the post and comparisons borrowed from the voice samples. Read the opening and ending beside the chosen sample. If the first paragraph could sell any product, replace it with the specific thing you tried. If the last paragraph just says it was a learning experience, end on what you check or do differently now. Check every number, link, attribution and screenshot. Keep private names, paths, sessions and operational details out of public copy **and** repo notes.

## Approved voice edit: personal workflow

In [Software Factory](../../../_posts/Software_Factory.md), the opening changed from “I’d quite like to have 5 coding agents working on an experiment for me at Banana Split.” to “Over the past 2 weeks I’ve been changing quite a bit about how I develop software.” The rest of the paragraph shows the work Hong Yi still had to do by hand. Seeing people run 10 instances of Astra gives him a personal reason to change it. Go straight to the thing he tried next; the reader doesn’t need a project introduction or a tour of the proposed setup.

For this kind of piece, follow a decision through the experiment that challenged it. Let the reader see why fewer tool calls looked promising before revealing how long the work took. When crediting an influence like pstack, show what Hong Yi changed in his own skill and what happened when he tried the same task without it. A tie is worth keeping. End on the next comparison he actually wants to run. Borrow this sequence only where the evidence fits, not the phrasing, numbers or anecdotes.

## Hand back control

- Keep proposed copy in the reply or a fresh `drafts/<topic>/` folder. Check for existing work first. Follow the [site map](../../../README.md#how-a-post-reaches-the-site). Don't change `_posts`, `_mainIntroduction`, ordering or public assets for a proposal. No push or deploy without a separate request.
- Return the copy separately from open questions. For voice calibration, ask which *line* Hong Yi would change. When asked to remember an edit, add one approved before/after here with the reason and the kind of piece it applies to. Never learn from your own unreviewed drafts by default.
