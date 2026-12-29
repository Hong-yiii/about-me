---
title: 'How I’m building my software factory with T3 Code'
excerpt: >-
  I still use Pi, I still work from my Mac and most of the heavy lifting still
  happens on Linux. So why did I move everything over to T3 Code?
coverImage: /assets/blog/Software_Factory/cover.png
date: '2026-12-23'
author:
  name: Hong Yi
  picture: /assets/blog/authors/ProfilePhoto.jpg
ogImage:
  url: 'https://www.hongyiii.dev/assets/blog/Software_Factory/cover.png'
---

Over the past 2 weeks I’ve moved pretty much all my development over to [T3 Code](https://t3.codes/).

In [my last post](/posts/One_Laptop_Many_Agents) I wrote about how I was using cmux to manage a bunch of Pi sessions across my Mac and a few Linux machines. I was pretty happy with that setup.

Then I started seeing guys on X running 10 instances of Astra at once and felt like I was really missing out.

I think I’d have an easier time running 10 agents on different projects than 3 on the same project. As soon as they’re working on the same thing I end up spending half my time telling one agent what I just discussed with the other 2.

The agent I’ve just had the discussion with could probably brief the other 2 a lot better than I could from memory.

I could already see all my sessions in cmux. What sold me on T3 Code was that **Pi could manage the other sessions for me**.

## My current setup

Most of the time I’m talking to Astra in Pi. I like tinkering with Pi and I’ve got [my setup](https://github.com/Hong-yiii/pi_harness_setup) pretty much identical across all my machines.

I still work from my Mac. The heavier builds go to my Linux dev machine and if I need CUDA I use my homelab.

If I know I’m going to spend the afternoon working on Linux, I’ll just start the T3 thread there. All the files and tools are already on that machine. There’s very little reason to get an agent on my Mac involved.

What I like is that I don’t have to make that decision at the start. Halfway through a conversation on my Mac I can get Pi to start a separate session on Linux. That session can in turn get a few Kimi workers to write code in parallel. I can open those threads if I’m curious what’s going on, but I’m still talking to the agent I started with.

*The OpenClaw bit in [the diagram](/assets/blog/Software_Factory/cover.png) is where I’d like to go with this. I haven’t hooked it up yet.*

For computer use I really like Codex. I was looking into adding browser automation to Pi before I realised I could just get Pi to ask Codex to do it for me.

I can run Astra in both Pi and Codex. I used to think of that as a choice I had to make based on which harness I preferred. Turns out I’m quite happy using both in the same task.

One feature of T3 I use a surprising amount is inline HTML. I’m actually writing this post in T3, getting Pi to render the draft in the chat and telling it which bits I don’t like as I read it.

## How much context do I give the other agents?

It depends on how much effort I’ve put into convincing the first one that I’m right.

If I’ve spent a while with Astra figuring out how to implement something, I want the agents writing the code to know what we decided and why. It’s particularly useful to tell them what we’ve already tried and ruled out. Otherwise there’s a pretty good chance they’ll independently rediscover the solution we just spent all that time deciding against.

If I’m getting a second opinion on whether this is a good idea at all, I’d quite like an agent that missed that entire conversation.

I use Pi’s subagents quite a bit for this. They start fresh. I can get one to read the original request and the actual diff without giving it Astra’s very convincing explanation of why the implementation works.

I also delegate a lot of the reading. I don’t mind an agent going through half the repo to figure out where a change needs to be made. I just want the relevant bits back in my main thread so we can look at them together.

I’m happy to pay a bit of a time penalty for that. The context I’m trying to hang on to is the discussion we had about what to build. I can always get another agent to read the repo again.

## I did go a bit overboard with delegation

Having gone through all the trouble of setting up Kimi workers, I was wondering why Astra was still writing so much of the code itself. So I changed its instructions to get it to delegate more.

I tried the same 2 small coding tasks on my Mac before and after the change. The number of tool calls Astra made went down from 40 to 31. I was quite happy with this until I looked at how long I’d been waiting.

[![Parent tool calls and total time for two small coding tasks. Original: 40 calls in 165 seconds. Delegating both: 31 calls in 294 seconds. Keeping both with the parent: 31 calls in 138 seconds.](/assets/blog/Software_Factory/delegation.png)](/assets/blog/Software_Factory/delegation.png)

*Same 2 requests, one run each per setup. I’ve added the times together. The first graph only counts what the main agent did. [My notes from trying this out](https://github.com/Hong-yiii/pi_harness_setup/blob/main/docs/history/2026-12-17-delegation-trial.md).*

On one of the tasks, just waiting for Kimi to come back took longer than it had taken Astra to do the whole thing itself.

The last row is what happened when I let Astra decide again, this time with instructions to keep small changes together with their tests. It kept both jobs. Same 31 tool calls, less than half the time.

I wouldn’t pick a model based on this. I did take out the instruction to delegate every small fix though.

I’d been using delegation and parallelism almost interchangeably. There was very little parallelism going on here. Astra had to understand the problem well enough to explain it to Kimi, wait for Kimi to fix it, then understand the fix well enough to review it.

These days I’m a lot more interested in **what Astra can get on with while Kimi is working**.

## Chasing verification

One thing it can do is figure out how we’re going to tell if any of this works.

I give each agent writing code in parallel its own Git worktree. That way they can all edit files and run their tests without getting in each other’s way. It also means all 5 agents can come back and tell me their tests pass and **nobody has run the code I’m about to merge**.

I want the original Pi session to put the patches together. It’s in a pretty good position to know which bits need to be tested again because it was the one that split up the work in the first place.

What I find a lot more interesting is getting it to work out what I’m going to do the moment I get my hands on the software. I enjoy going back and forth with Pi figuring out how to build something. I’m a lot less keen on copying commands from Pi into my terminal and pasting the errors back into Pi. Especially when it could have just run them itself.

I’ve been spending quite a bit of time on [my Pi skills](https://github.com/Hong-yiii/pi_harness_setup/tree/main/skills) lately trying to get this right. One idea I’ve borrowed from Lauren Tan’s [pstack](https://github.com/cursor/plugins/tree/main/pstack) is to go back through the things I keep correcting my agents on and see what I can change in the repo itself.

I used to put a lot of this stuff in `AGENTS.md`. These days if I can write a check for it, I’d rather the next agent find out the moment it makes the mistake, while it still has all the context to fix it.

I’ve also started asking a slightly uncomfortable question given how much time I spend customising Pi. Would it have done the same thing anyway?

I [tried this with my verification skill](https://github.com/Hong-yiii/pi_harness_setup/blob/main/docs/history/2026-12-16-portable-pi-acceptance.md). Pi picked up the skill when I wanted it to, ran the software the way a user would and caught the bug. I gave a fresh session the same task without the skill and it did exactly the same thing.

I’d quite like to try that with the rest of my setup and see how much of it I can delete.

In the meantime, if you’re one of the guys running 10 instances of Astra, I’m still curious. How many of them are you actually talking to?
