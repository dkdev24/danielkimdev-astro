---
title: "Letting a Claude Cloud Project Work on My MacBook"
description: "I connected my MacBook to a Claude cloud project and handed it two local tasks: finding images and checking AWS. Here's how the two connection types differ, how to set them up, and what to check about permissions."
lang: en
translationKey: claude-cloud-project-local-computer
tags: [automation, ai-llm]
pubDate: 2026-12-24
draft: false
---

**What you'll get from this post**

- The two ways a Claude cloud project can use your computer, and how they differ. A cloud session can reach into a folder on your machine, or the session itself can run there.
- Two real tasks from start to finish. Claude found images that weren't in any repository and added them to a blog post, then checked my GPU servers with the AWS CLI already signed in on my MacBook.
- A simple rule for which tasks to keep in the cloud and which to send to your machine.
- The permission problem to check before you connect. A local session uses whatever access your signed-in accounts have.

**Good fit:** you use cloud agents and they keep getting stuck on local files or tools that only your computer is signed in to.

**Keep in mind:** this is one day (December 24, 2026), one MacBook and two tasks. Claude projects are still in public beta, so menus and plan support may change.

A coding agent in the cloud keeps working after I close my laptop, and it can run several tasks at once. But it can't use files I never pushed to GitHub, or tools that are only signed in on my computer. So I always had to decide up front whether a task belonged in the cloud or on my own machine.

With [Claude projects](https://code.claude.com/docs/en/claude-projects), I found I could use both in one place. You hand over a list of tasks in one conversation, and Claude starts a thread for each and runs them in parallel. Threads are cloud sessions by default. I could bring in my MacBook only for the tasks that needed it.

## Where the cloud got stuck

It started with a blog post. I pointed Claude at my notes from testing open image models and asked it to write and publish a post. Working in the cloud, it read the notes from the repository and published [the image model comparison](https://danielkimdev.com/blog/open-image-models-one-gpu/). The post about image models had no images in it.

The test images weren't in the repository. They were in S3 (AWS file storage) and on my MacBook, and the AWS keys in the cloud environment were rejected, so S3 was out too. Claude asked me to upload a few.

I decided to try connecting the MacBook to the project instead.

## Task 1: find the images on my MacBook

Once I said the MacBook was connected, a card appeared in the thread asking for access to a folder. About 30 seconds after I allowed it to read files, Claude had found the images. It put together three comparison pictures, added them to the Korean and English posts, and had them live about 11 minutes after I approved access.

The pictures also exposed a mistake. The post had said that one model was mostly to blame for putting modern naval caps on ancient Greeks. When Claude looked at the actual images, two other models had done the same thing, so it corrected the text. The first version had been written from text notes alone.

That thread stayed in the cloud the whole time. Only the image files came from my MacBook, and the editing, build and publishing all happened in the cloud.

## Task 2: check my servers with the AWS CLI on my MacBook

If Claude could read my files, I figured it could probably use my local tools too. I asked whether it could work on AWS through the CLI or MCP (Model Context Protocol, a standard for connecting agents to outside tools), and it suggested a read-only check to see if my GPU servers were still running.

This time the thread ran on the MacBook itself, as a Claude Code session started through [Remote Control](https://code.claude.com/docs/en/remote-control). The AWS CLI and the AWS MCP server were already signed in and worked with no extra setup. I had the results in about three minutes.

The GPU servers were all stopped, as they should be. The error was in my documentation. It listed [g6e.xlarge](https://aws.amazon.com/ec2/instance-types/g6e/) at about $1.34 an hour, but AWS's price list and my bill both put the Seoul rate at $2.288.

I approved each round of fixes before Claude made it. It corrected the docs and code comments in the repository and pushed them, then updated a config file for another agent installed on the MacBook. That file lives outside the repository, so a cloud session looking only at the repository would never have seen it. My Windows PC has a copy too, but it wasn't connected, so that one is still mine to fix.

## The two connections aren't the same

I'd describe both tasks as "connecting my MacBook," but they work differently.

| | Cloud session using a folder | Thread running through Remote Control |
|---|---|---|
| Where the session runs | In the cloud | On your computer |
| How it connects | Claude desktop app | Claude desktop app or a terminal |
| Tools and settings | The cloud environment, plus files and commands on your computer when needed | Your computer's CLIs, MCP servers and Claude Code settings |
| If the computer sleeps | The session stays, but can't reach local files or tools | The thread pauses |
| What I used it for | Finding images and editing the post | Checking AWS and fixing docs |

The desktop app is required for the first one. For the second, running `claude remote-control` in a terminal works too.

One thing didn't match the documentation. The [official docs](https://code.claude.com/docs/en/claude-code-on-the-web#use-a-folder-on-your-computer-from-a-cloud-session) describe the first option for sessions you start yourself outside a project. It worked in my project thread anyway. Since that isn't documented yet, I can't say whether it will work for every account.

## Setting it up

With the desktop app, the documented steps are:

1. In the Claude desktop app, open **Settings > Claude Code** (or **Settings > Code**) and set the Remote Control dropdown to **Continue and start new sessions** or **Only start new sessions**.
2. To let cloud sessions use a folder too, turn on **Let cloud sessions use this computer**.
3. Add the folder you want to work in to the **Folders** list.
4. In the project conversation, ask for a task on your computer. When the access card appears, check the folder and allow it.

The app has to stay open and the computer has to stay awake while the work runs. Projects are in public beta on the Pro, Max, Ultra, Team and Enterprise plans, with a gradual rollout on the individual ones. On Team and Enterprise, an organization owner has to turn on both projects and Remote Control first. Projects have their own prerequisites, listed in the [organization setup guide](https://code.claude.com/docs/en/claude-projects#turn-projects-on-for-your-organization). Using a folder from a cloud session has narrower support: the docs list only Pro, Max, Ultra and Team, and on Team the owner also has to turn on **Remote tool calling**.

## Check permissions first

Permissions worried me the most. A thread running on your computer uses the credentials that are signed in there. If your AWS profile can delete things, so can the agent.

The check I asked for was "read-only," but that was an instruction in a prompt. Nothing in the permissions enforced it. Claude followed the instruction, but if I were going to hand over the same check regularly, I'd create a separate read-only profile.

Choosing a folder doesn't limit the agent to that folder. According to the docs, commands start in that folder but can reach files outside it, and in auto mode Claude runs commands and edits files without asking each time. Project threads on your computer use auto mode by default. To limit it, add deny rules to `~/.claude/settings.json`, and on macOS or Linux turn on the sandbox for shell commands as well.

## Which tasks to send to your computer

After these two tasks, I plan to split work like this:

- **Keep it in the cloud** when everything it needs is in a repository. Writing, code changes and pull requests fit here, and they keep going with my computer off.
- **Connect a folder** when a cloud task turns out to need local files, like test output that was never committed.
- **Run it locally** when it needs a signed-in CLI, a local MCP server or config files outside the repository.

The docs also mention local databases, device emulators, APIs behind a VPN and Xcode builds. I haven't tried those. And if every task needs your machine, a normal local session is a better fit than a project.

## Conclusion

I no longer had to carry files and information between environments. There were no images to pick out and upload, and no AWS output to paste into a chat. I allowed access, checked the results and decided what to change.

Two tasks can't tell me how much more productive this makes me. The computer also has to stay awake, so I wouldn't make an overnight automation depend on it yet. But if your cloud agents often stop because something is only on your computer, it's worth trying. Start with a small check that only reads.

### References

- [Claude projects](https://code.claude.com/docs/en/claude-projects) (official docs)
- [Use a folder on your computer from a cloud session](https://code.claude.com/docs/en/claude-code-on-the-web#use-a-folder-on-your-computer-from-a-cloud-session) (official docs)
- [Remote Control](https://code.claude.com/docs/en/remote-control) (official docs)
- [Claude Code permissions](https://code.claude.com/docs/en/permissions) (official docs)
- [Claude Code sandboxing](https://code.claude.com/docs/en/sandboxing) (official docs)
