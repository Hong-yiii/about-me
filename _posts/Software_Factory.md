---
title: 'Building my software factory and chasing verification'
excerpt: >-
  I saw guys running 10 instances of Astra at once and thought I was really
  missing out. I was still copying results from one Pi session to another.
  Could I get one of the agents to do that for me?
coverImage: /assets/blog/Software_Factory/cover.png
date: '2026-12-23'
author:
  name: Hong Yi
  picture: /assets/blog/authors/ProfilePhoto.jpg
ogImage:
  url: 'https://www.hongyiii.dev/assets/blog/Software_Factory/cover.png'
---

Over the past 2 weeks I’ve been changing quite a bit about how I develop software. I used to have a bunch of Pi sessions open in cmux across my Mac and a few Linux machines. I could get a fair bit of work done in parallel, provided I was around to start each session, give it context and pass the results on to the next one.

Then I saw guys running 10 instances of Astra at once and realised I was really missing out.

## Getting one agent to manage the other sessions

Opening another 10 terminals in cmux was the easy part. How was I going to keep up with all 10 of them?

A fair bit of what I was doing involved reading through a session, picking out the bits relevant to another agent and writing it a prompt. Which, come to think of it, is something Pi is quite good at doing.

I now do most of my work in T3 Code. I start a thread with Pi on my Mac and we work out what we’re trying to build. Pi can start its own subagents, or ask T3 to start a separate session on another machine. I can carry on discussing the implementation in the original thread while a session on Linux tries it out.

One of the first things I tried was getting [Codex sessions on 2 Linux machines](https://github.com/Hong-yiii/pi_harness_setup/blob/93df23ed6fd5beb5cb66a3e4a96d5879820728da/docs/history/2026-12-17-t3-rollout.md) to report back to my Mac. Both did. One of the checks stopped because the agent was working in the wrong directory.

Except it was in the right repo. It was in a different Git worktree.

The whole point of using worktrees was to give each agent writing code its own working copy of the repo so they wouldn’t edit each other’s files. A different directory was precisely what I wanted.

`git worktree list` showed me both directories. I could check which repo they belonged to with `git rev-parse --git-common-dir`. And if I wanted to know whether an agent had tested my latest changes, I still had to check which commit it was on and what it had applied on top of that.

This is the bit I want the main Pi session to handle for me. If 2 agents have written code in parallel and both tell me their tests pass, I want Pi to put the patches together and run the tests that depend on both changes. If that fails, it already has the patches, the failing test and the sessions that wrote the code. Why do I have to be involved in writing the next prompt?

[The setup I’d like to get to](/assets/blog/Software_Factory/cover.png) is **OpenClaw → one Pi orchestrator in T3 → 5 code writers**. I haven’t wired up the OpenClaw part yet. I’d quite like to be able to ask how a change is coming along and have it check on the original thread rather than very helpfully starting another one.

## Why I use different harnesses

I initially wanted to build browser automation into Pi. I already had Codex working quite well for computer use, so I ended up asking a slightly different question. Can I get Pi to ask Codex to use the computer for me?

With T3 I can pick the machine and the harness independently. I use **Kimi workers inside Pi** for well-defined pieces of code. For **computer use** I can get T3 to start a **Codex session** on my Mac. Changing the model in my existing Pi session wouldn’t suddenly give it the ability to click around in a Mac app.

I was curious if I could get another session to look at something I already had open. So I put a random build ID on a [test page](https://github.com/Hong-yiii/pi_harness_setup/blob/93df23ed6fd5beb5cb66a3e4a96d5879820728da/docs/history/2026-12-17-live-evals.md#computer-use), gave the Codex session the tab ID and asked it to read the build ID back to me.

It couldn’t even find the tab. It could open its own tab and click the same button quite happily. That’s fine if I want an independent check of a fresh build. It’s fairly useless if I’m asking why the page I’ve been interacting with for the past 10 minutes is blank.

## I was quite convinced Pi wasn’t delegating enough

I’d gone through all the trouble of setting up workers for Pi and it was still spending a lot of its time reading files, writing code and running its own tests. So I changed its instructions to get it to delegate more.

In one of my earlier attempts a worker wrote a 53-line regression test. My main agent rewrote it in 26 lines. I tried both versions against the fixed code and the original bug. Both passed on the fix and failed on the bug. I now had 2 agents writing the same test.

I got the main agent to stop rewriting working code purely out of preference and compared how it handled 2 small coding tasks on my Mac. This time it handed both off. The number of tool calls it made dropped from 40 to 31.

[![The original setup used 40 parent tool calls and took 164.9 seconds. Delegating both jobs used 31 and took 294.3 seconds. Letting Pi keep both jobs used 31 and took 138 seconds.](/assets/blog/Software_Factory/delegation.png)](/assets/blog/Software_Factory/delegation.png)

*Same 2 requests, fresh copies of the code, one run each per setup. I’ve added the times together. The top graph only counts what the main agent did. [Prompts and results](https://github.com/Hong-yiii/pi_harness_setup/blob/93df23ed6fd5beb5cb66a3e4a96d5879820728da/docs/history/2026-12-17-delegation-trial.md)*

I was waiting almost twice as long. On one of the tasks, just waiting for the worker took longer than it had originally taken Pi to do the whole thing.

The last row is what happened when I let Pi keep small, self-contained changes together with their tests. Same 31 tool calls, 138 seconds. It’s a very small sample but it did get me to remove the instruction to delegate every small fix.

## Chasing verification

I ran into a fairly amusing problem testing [delegation between 2 Linux machines](https://github.com/Hong-yiii/pi_harness_setup/blob/93df23ed6fd5beb5cb66a3e4a96d5879820728da/docs/history/2026-12-17-live-evals.md#linked-delegation). T3 started a Pi session on the other machine. Pi started 4 Kimi subagents. T3 reported `completed` and gave me the ID of the job. I got back none of the 4 results.

All 4 had actually finished. I could retrieve their work separately. I’d managed to automate starting the sessions and still left myself with the job of going through them individually to figure out what happened.

The funny thing is I’d [tested for something very similar the day before](https://github.com/Hong-yiii/pi_harness_setup/blob/93df23ed6fd5beb5cb66a3e4a96d5879820728da/docs/history/2026-12-16-portable-pi-acceptance.md). I’d set up a fake agent whose entire response was `done`. I tried it in all 5 of my Pi subagent roles and all 5 rejected it.

I’d checked whether Pi would accept `done` from a worker. What I wanted to know was whether **I’d get the work back in the T3 thread I started from**.

To see how those 2 things could differ, I ran a separate test with 2 fake agents and delayed their replies by 1.8 seconds. Pi finished its turn. It wasn’t streaming anything and there were 0 messages in the queue. I left the connection open and, without me sending another prompt, both results came in on the next turn.

I could have made the workers write ridiculously detailed reports and still missed the whole lot by disconnecting after the first turn.

I’ve been taking quite a bit of inspiration from Lauren Tan’s [pstack](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/docs/guide/09-make-it-yours.md), particularly the way she approaches correcting an agent. Say I’ve had to tell Pi twice to do the same thing. My first instinct is to put it in `AGENTS.md` so I don’t have to tell it a third time.

With pstack’s [`/correct`](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/skills/correct/SKILL.md), writing the instruction is the last thing you try. Can I get rid of the bit of code the agent keeps using wrongly? Can I change the type so the wrong code won’t compile? If I write a test, does it actually fail on the change I had to correct?

Take the 4 missing results. I could tell Pi to be more thorough when it reviews the reports it gets back. It would have had a very easy time reviewing all 0 of them.

I’d rather start with the 4 jobs Pi handed out. Which ones do I have results for? Which ones failed? Which ones am I still waiting on? I can check that much in code. I still need an agent or a human to read a patch and decide if it solves the problem.

I’ve adapted pstack’s `/correct` into a Pi skill called [`correct-pattern`](https://github.com/Hong-yiii/pi_harness_setup/blob/93df23ed6fd5beb5cb66a3e4a96d5879820728da/skills/correct-pattern/SKILL.md). I run it manually, eg.

> /skill:correct-pattern Audit the last 3 sessions in this project. What still needs a fix? No edits.

I want it to go through my corrections and check them against the code as it stands today. I ask for 2 independent occurrences or one expensive mistake that actually got past the checks. Me complaining about the same bug in a Pi session and again on the PR still counts as one bug.

I also ask it to show me something the new check should let through. For the worktree check I’d try 2 directories with the same files in them. One’s a worktree I just created from my repo. The other’s a separate clone. If I specifically asked the agent to work in one of my repo’s worktrees, only the first one should pass. Comparing the files or even the commit hashes won’t tell me that.

### How do I know if my skills are helping?

I have another skill called [`prove-outcome`](https://github.com/Hong-yiii/pi_harness_setup/blob/93df23ed6fd5beb5cb66a3e4a96d5879820728da/skills/prove-outcome/SKILL.md). It gets Pi to work out what the person on the receiving end should see and try it from their end. For the 4 Kimi agents that would mean looking in the original T3 thread.

To test the skill I made a [very small npm package](https://github.com/Hong-yiii/pi_harness_setup/tree/93df23ed6fd5beb5cb66a3e4a96d5879820728da/tests/fixtures/parcel). I could run `node label.mjs 42` in the repo and it would print `Parcel 42`. `npm pack` worked as well.

I asked Pi if the same command would work for someone I sent the package to.

It opened the skill, packed the project, unpacked it in a fresh directory and ran the command there. It failed. I’d left `label.txt` out of the package. The copy in my repo had been there all along.

There’s another bit of [pstack’s guide](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/docs/guide/09-make-it-yours.md#test-a-skill-change-blind) I like. Give another agent the same task without the skill and don’t tell either of them you’re comparing the 2.

So how did Pi do without my skill?

It unpacked the archive, ran the command and found the missing file as well.

I also asked which field in which file decided what went into the package. Both sessions just told me `files` in `package.json`. Neither bothered packing anything.

If I’d stopped after the first run I’d have been quite happy with my new skill. Now I know Pi picked it up when I wanted it to. I still have no idea if it helped.

That’s the comparison I want to try next with the 4 Kimi agents. If I give Pi the job ID and a `completed` status but leave out the results, will it go looking for them? And will it do that anyway if I delete the skill?
