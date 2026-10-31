# Beads talk: dry run (an analysis, not a recommendation)

15-minute slot with a **live local demo**: Claude Code agents build a small Java project while the dashboard shows the work. The script runs about 14:30 at a normal conversational pace (about 130 words per minute). The demo gets 5 minutes: a 35-second intro (slide 6) and the recorded video (slide 7).

13 slides. Present from the web deck (animations, click steps and an animated preview board on the demo slide): https://claude.ai/artifact/KckMWEaMV3NQTaM4XLyex4. The web deck is the only version of the slides: there is no .pptx in this folder. If you need an offline copy, export it from the deck (Share, Export, PowerPoint or PDF). There are no click steps: every slide shows everything when it opens. On slide 7 you play the recorded demo, `beads-demo-dryrun.mp4` (4:24, no sound), and comment over it; the notes have what to say at each video time.

## Timing

| # | Slide | Start | End | Length |
|---|---|---|---|---|
| 1 | Title | 0:00 | 0:15 | 0:15 |
| 2 | AI agents forget things | 0:15 | 0:55 | 0:40 |
| 3 | Where Beads comes from | 0:55 | 2:10 | 1:15 |
| 4 | Tasks connected like beads | 2:10 | 3:00 | 0:50 |
| 5 | How the agent works | 3:00 | 3:50 | 0:50 |
| 6 | One line starts it all | 3:50 | 4:25 | 0:35 |
| 7 | Live demo (video) | 4:25 | 8:50 | 4:25 |
| 8 | Under the hood: Git for your tasks | 8:50 | 10:05 | 1:15 |
| 9 | Inside the database | 10:05 | 11:20 | 1:15 |
| 10 | Problems I found using it | 11:20 | 12:05 | 0:45 |
| 11 | Other tools like Beads | 12:05 | 12:45 | 0:40 |
| 12 | Pros & cons: what I found | 12:45 | 14:05 | 1:20 |
| 13 | That's all | 14:05 | 14:30 | 0:25 |

**Total:** about 14:30, with about 30 seconds of spare time. The script was measured at about 130 words per minute, a normal conversational pace.

**Check the clock at:** slide 4 by 2:10, slide 7 (video) by 4:25, slide 11 (alternatives) by 12:05.

**If the video part runs long:** you don't need to pause at every cue. Let the fast-forward part (1:04 to 2:57) play with one or two comments, and skip the Graph view at the end. You can also shorten slide 9 to the issues table and the history.

## The live demo

**Only if you run the demo live instead of playing the video.** With the video (slide 7), skip this section.

**Not measured yet with the current spec.** The spec now also builds a web page (a 4th task, after the cart), so the run is longer than the earlier tests (2:45 and 3:15, with 3 tasks). Time the first rehearsal. **Rehearse it at least twice**, the day before and on the day, on the laptop you will use.

### What the audience sees

- Left: Claude Code in a terminal.
- Right: the dashboard (Bead Me Up, Scotty) in the browser, on the **Board** view.

You type `bd init --non-interactive` and start the dashboard, then one line for Claude. Claude plans 4 tasks, two agents build in parallel, a reviewer checks, the cards move, and new bug cards appear. At the end you start the shop and show it working in the browser, then the **Activity** and **Graph** views.

### Already installed on this Mac

Java 21 (SDKMAN), Maven, Git, Node 22, Claude Code, `bd` 1.3.2 (`@beads/bd`) and the dashboard (`scotty`). Nothing to install. The steps to install them are in `beads-examples/README.md`.

### Before every run (each new terminal)

Java must be 21. The default here is 17, and the agents run `mvn`, so with 17 the build fails.

```bash
sdk use java 21.0.8-tem
java -version 2>&1 | head -1      # must say 21
```

### Reset the demo project (before each rehearsal and the day of the talk)

Run in this order. `setup.sh` deletes and recreates the folder. `--no-init` does everything **except `bd init`**: you type that one live.

```bash
bash ~/IdeaProjectsPocs/tech-pocs/personal/presentations/beads/beads-examples/setup.sh ~/beads-demo/shop --no-init
cd ~/beads-demo/shop
mvn -q test                       # downloads JUnit now, not on stage
claude                            # accept "trust this folder", then /exit
```

Tested: after `--no-init` the folder has the spec, the agents in `.claude/` and a plain git repo, with no `.beads`. A live `bd init --non-interactive` then takes about 6 seconds and leaves `git status` clean. Without `--non-interactive`, `bd init` asks questions in a terminal.

### Right before the talk

Open three terminals (the third is for starting the shop at the end), all on Java 21 (see above), all in the project folder, and have the browser ready on the right:

```bash
cd ~/beads-demo/shop
```

Don't start anything yet. The setup is typed on stage (next section).

### Live setup (about 40 seconds, after the slide 6 intro)

Terminal 2 (Claude Code terminal, on the left):

```bash
bd init --non-interactive         # ~6 s, no questions
ls -a                             # .beads, CLAUDE.md, AGENTS.md appear
bd list                           # "No issues found"
```

Terminal 1 (dashboard): the browser opens on the empty Board. If you see the project picker, click **Add project** and choose `shop`.

```bash
POSTHOG_KEY= scotty
```

Back in Terminal 2, start Claude Code:

```bash
claude --permission-mode acceptEdits --allowedTools "Bash(bd:*)" "Bash(mvn:*)" "Agent"
```

Terminal on the left, browser on the right. Big terminal font (Cmd +). Browser zoom about 125%, so the cards are readable. To stop the dashboard: Control+C.

**Time:** this uses most of the 45 seconds of slack (runs took 2:45 and 3:15 in a 5:00 slot, with the 45-second intro). If you are behind, skip `ls -a` and `bd list`, or fall back to a full `setup.sh` (without `--no-init`) and start at `scotty`.

**Untested, check in the first rehearsal:** the dashboard is started after `bd init`, and `claude` is opened (and trusted) before `bd init` added its hook in `.claude/settings.json`. If Claude Code asks for a new approval on stage, accept it, then rehearse again to see whether it comes back.

### Run it (about 4 minutes)

Type exactly this:

```
/coordinate Build everything in SPEC.md.
```

| Time | What you see | What you say |
|---|---|---|
| 0:00 | Empty board | "The spec: a small Java shop with a web page, four features. On the right, the dashboard. Empty." |
| 0:20 | 4 cards, the cart and the web page are Blocked | "Claude planned four tasks. The cart waits for the catalog and the discounts. The web page waits for the cart." |
| 0:40 | 2 cards In Progress | "Two agents work at the same time. Each one writes the code and the tests. I'm not typing anything." |
| 1:30 | Reviewers run | "Now the reviewer checks each task. It runs the tests and compares the code with the spec." |
| 2:00 | Cards move to Done, the cart starts | "Approved, so the coordinator closes the task. Now the cart is ready, and a new agent starts on it." |
| next | The web page task runs, then its review | "Last task: the web page. It uses the cart we just built." |
| waiting | Bug cards appear in Ready | "If the reviewer finds a small problem outside the task, it's saved as a bug. Watch the new cards." |
| end | Claude prints the final report | "All tests passed. Nothing was committed. I still review the code." |
| end + 0:20 | The shop in the browser | In **Terminal 3** run the two lines below, open http://localhost:8080. Add 2 apples and 1 milk, type `SAVE10`: "Here is the result of the agents' work." Total should show 2.52. |
| end + 0:50 | Activity and Graph | Click **Activity**: "Everything the agents did, newest first." Click **Graph**: "How the tasks and bugs are connected." |

Terminal 3 (Java 21 active), once Claude has finished:

```bash
cd ~/beads-demo/shop && mvn -q compile && java -cp target/classes com.example.shop.Main
```

Stop the shop with Control+C. Check ahead of time that port 8080 is free (`lsof -i :8080`); if not, add a port at the end of the `java` line, for example `... com.example.shop.Main 8081`.

### If something goes wrong

- **Claude asks a question:** answer short, then let it continue.
- **A permission prompt appears:** approve it. (It means a command is not in `--allowedTools`.)
- **The board doesn't move:** refresh the browser. It polls `bd` for changes.
- **Nothing works:** "Live demos, right?" Press Esc and play the recorded video on slide 7 instead.

## Before you start

- [ ] Presenter view on, notes visible, timer running
- [ ] Video `beads-demo-dryrun.mp4` opens and plays on this laptop (full screen, sound off), and you know how to switch back to the slides
- [ ] (Live option only) Demo rehearsed today, then reset with `--no-init` (Java 21 active, new project, folder trusted, `mvn -q test` run once)
- [ ] Three terminals open in `~/beads-demo/shop`, all on Java 21, nothing started yet; port 8080 free; browser on the right with zoom set
- [ ] Live setup ready to type: `bd init --non-interactive`, `ls -a`, `bd list`, `POSTHOG_KEY= scotty`, then the `claude --allowedTools` command; terminal font big
- [ ] Repo link ready to paste in the chat: https://github.com/gastownhall/beads

## Run-through, slide by slide

### 1. Title  (0:00 to 0:15)

**Key message:** Introduce Beads in one sentence.

Hi everyone. Today I'm going to present a tool for AI coding agents called Beads.

It's an open source to-do list that helps the agents remember their work.

**Bridge to next slide:** "Let's start with the problem."

### 2. AI agents forget things  (0:15 to 0:55)

**Key message:** Agents forget: the plan, the notes and the bugs. Beads was created to fix that.

The problem is that AI agents forget things. When the chat gets too long, or when you open a new session, you lose the history. If you write the plan in markdown files, after a few days you have many files, and you don't know which one is right. And when the agent finds a bug in the middle of a task, it mentions it once, and then it's lost. Beads was created to fix this. It gives the agent a place to write down its work.

**Bridge to next slide:** "Beads was created to fix this." (next: where it comes from)

### 3. Where Beads comes from  (0:55 to 2:10)

**Key message:** Gas Town got huge attention but its creator stopped using it in Sept 2026. Gas City is small but active. Beads has the most stars: the memory part is what people keep.

Beads was created in October 2025.

In January, Gas Town came out, built on top of Beads. Gas Town works like a factory. One agent, called the Mayor, gives work to twenty or thirty other agents, and everything is stored in Beads. It got a lot of attention, with almost nineteen thousand stars on GitHub. But in September, its creator said that it had effectively burned down. The agents kept finding two more things to do and never finished, and in the end it was only being used to build Gas Town itself.

Gas City came out in April. It's a toolkit to build your own orchestrator, and it also runs on Beads. It's much smaller, with about one and a half thousand stars, but it's active, and there's a small startup behind it.

Beads has twenty-nine thousand stars and more than forty thousand downloads a month. So the big orchestrators are struggling, but people keep using the memory part.

**Bridge to next slide:** "So what is a bead?"

### 4. Tasks connected like beads  (2:10 to 3:00)

**Key message:** Tasks know what they wait for, so the agent knows what's next.

So what is a bead? It's just a task, and tasks can be connected to each other. Each task gets a short ID. And has a priority, from P0, which means drop everything, to P4, which means someday. Each task also has a status. Now following here, The token endpoint is done, the login UI is in progress, and the tests are waiting for the UI. So when the agent asks what it can do now, Beads knows the answer, and it's not the tests. The red one is a bug that the agent found while it was working. It saved the bug as a new task, linked to the place where it found it, so the bug doesn't get lost.

**Bridge to next slide:** "How does the agent use it?"

### 5. How the agent works  (3:00 to 3:50)

**Key message:** Five steps. The agent keeps the list, not you.

How does the agent use Beads? It follows the same five steps every time.

Step one is catch up. In a new chat, the agent runs bd prime and reads the rules and its notes.

Step two is pick. bd ready shows only the tasks that have nothing blocking them.

Step three is claim. The agent runs bd update with claim, which means this task is mine.

Step four is write it down. If the agent finds something new, it runs bd create.

Step five is finish. The agent runs bd close, and the tasks that were waiting can start.

The key idea is that I don't update this list. The agent does. Tomorrow, in a new chat, I just ask what's next, and it continues from there.

One agent is easy. So what happens with many agents?

**Bridge to next slide:** "So what happens with many agents?"

### 6. One line starts it all  (3:50 to 4:25)

**Key message:** A mini Gas Town: a coordinator, implementers and a reviewer, started by one command.

Remember the Mayor and the workers from Gas Town? I built a tiny version of that idea with Claude Code. The main session is the coordinator. It reads the spec and creates the tasks in Beads. The implementer agents write the code, and a reviewer agent checks it. A task only closes when the reviewer approves it. And all of this starts with one line. Let's watch it.

*If you run the demo live instead of the video, use the talk track in the speaker notes of this slide and the section "The live demo" above.*

**Bridge to next slide:** "Let's watch it." (next slide, play the video)

### 7. Live demo (video)  (4:25 to 8:50)

**Key message:** What actually happened in a real run. Pause the video to comment.

[Play the video. The times below are video times.]

[0:00] This is a real run that I recorded. The terminal is on the left, and the dashboard is on the right.

[0:01] First I run bd init, and that's all you need to turn Beads on. You can see the new .beads folder, CLAUDE.md and AGENTS.md. And bd list shows that there are no tasks yet.

[0:22] Now I start the dashboard, which is called Bead Me Up, Scotty. It's empty for now.

[0:29] Then I start Claude Code. I allow it to run bd and mvn without asking me every time.

[0:44] And here is the one line. Coordinate, build everything in the spec. Now I take my hands off the keyboard.

[1:02] Let me pause here. On the board you can see four tasks that the agent created. The cart is blocked because it needs the catalog and the discounts, and the web page waits for the cart. It's the same kind of graph we saw before, but this time the agent made it.

[1:04] From here the video is in fast forward, and the clock at the top shows the real time. Two agents start at the same time, one on the catalog and one on the discounts. Each one writes the code and the tests.

[1:37] The reviewer approved both tasks, so the coordinator closes them, and the cards move to Done.

[1:40] Let me pause again. The reviewer found some small problems outside its task. It didn't fix them, and it didn't forget them either. They are now new bug cards, linked to the place where they were found.

[1:43] Now the cart is unblocked, and a new agent takes it. After that comes the web page, which is built on top of the cart.

[2:57] All four tasks are closed, and the coordinator runs the tests one more time.

[3:09] It's done, after about six and a half minutes in real time. All the tests pass, and nothing was committed. I still review the code myself.

[3:18] Let's see the result. I start the shop, add two apples and one milk, and use the code SAVE10. The total is two dollars and fifty-two cents, which is correct.

[3:50] This is the Activity view. It shows every step from every agent, in order, and nobody wrote this by hand.

[4:02] And this is the Graph, with all the tasks and bugs connected.

[4:24] So where is all of this stored? Let's open the hood.

**Bridge to next slide:** "So where is all of this stored? Let's open the hood."

### 8. Under the hood: Git for your tasks  (8:50 to 10:05)

**Key message:** Dolt is Git for tables: history, cell-level merges, random IDs and bd ready as a query.

So where does all of this go? It goes into a folder called .beads, inside your repo. Inside that folder there's a real SQL database called Dolt. You can think of Dolt as Git for tables instead of files. The agent talks to bd, bd writes to Dolt, and you can share the database through your normal Git remote.

Every change is a commit.

Merges happen cell by cell. If two agents change the same task, one the status and the other the priority, there's no conflict.

The task IDs are random. To not conflict.

Bd ready is just a query. The agent asks a short question and gets a short answer, instead of reading a huge file. One more detail.

**Bridge to next slide:** "Now let me show you what's actually inside."

### 9. Inside the database  (10:05 to 11:20)

**Key message:** Real rows from the demo: the issues table, the dependencies table, and 21 commits of history for one task.

This is what's really inside. At the top left is the issues table. There's one row per task, with the ID, type, title, status, and who's working on it. You can see the epic, the tasks, and a bug that the reviewer found. Each row has fifty-six columns, with things like the description, acceptance criteria, notes, close reason, and timestamps. Below it is the dependencies table, with one row per link. The cart is blocked by the catalog, and the web page is blocked by the cart. The last row is a bug that was discovered while working on the cart. On the right is the history of one task, the web page. Every change is a Dolt commit with its own hash. The task was created, claimed, got a note from the implementer and a note from the reviewer, and then it was closed. There are twenty-one versions in total, and you can open any of them. And bd ready is a SQL view on these two tables. It returns the open tasks that have no open blocker.

**Bridge to next slide:** "Before the comparison, some problems I found."

### 10. Problems I found using it  (11:20 to 12:05)

**Key message:** Beads is made for agents: hard for people to follow without a dashboard, and unfinished or blocked work is hard to manage.

Before the comparison, I want to share some problems I found when I tried to use it.

The first one is that Beads is made for agents, not for people. The agents create a lot of tasks for themselves. In my demo, the spec had four features, and at the end there were nine issues in Beads. Without a dashboard, it's hard for a person to follow what's going on.

The second one is that work that isn't finished, or is blocked, is hard to manage. Blocked tasks don't show up in bd ready, so they're easy to forget. If an agent stops in the middle, its task stays claimed until someone frees it by hand. And after my demo, there were four open bugs that nobody owned.

**Bridge to next slide:** "Beads isn't the only tool for this. Some other tools..."

### 11. Other tools like Beads  (12:05 to 12:45)

**Key message:** No winner: Tasks, Backlog.md, Taskmaster and Beads fit different situations.

Some other tools. Claude Code Tasks is built in, so there's nothing to install. But it lives outside your repo, and it only works with Claude. Backlog.md saves each task as a markdown file in your repo, and it has a board. It's easy to review in a pull request, but there's no database. Taskmaster is good at turning a spec into a list of tasks. And Beads gives you a real database and a dependency graph, but it also has more moving parts. For short work with only Claude, Tasks is enough. If you need the tasks in the repo for any agent, look at Beads or Backlog.md, depending on whether you want a database or plain files.

**Bridge to next slide:** "Now let's look at the pros and cons."

### 12. Pros & cons: what I found  (12:45 to 14:05)

**Key message:** What works: memory. What's hard: coordination and the coordinator's token bill.

Now let's look at the pros and cons. First, what works. The agent remembers between chats, it knows what to do next, and bugs don't get lost. What's hard is coordination. Only one agent can write to the list at a time, so one agent has to own it, like my coordinator. If an agent crashes, its task stays locked as in progress until someone frees it. And agents that work in parallel can still break each other's build. Beads remembers things, but it doesn't coordinate the work for you. The other hard part is tokens. More than ninety percent of the cost was the coordinator, because it reads the whole conversation again at every step. The workers, running on Haiku, were less than ten percent.

**Bridge to next slide:** "Let me wrap up."

### 13. That's all  (14:05 to 14:30)

**Key message:** Close and open for questions.

That's all. Thank you! Do you have any questions?

**Bridge to next slide:** Open for questions.

## Likely questions

- **How many tokens does this use?** My 3-task demo used about 1.2 million tokens, around US$0.26. Most are cache reads, which are cheap. The coordinator (Sonnet) was more than 90% of the cost: it re-reads its whole conversation at every step. The workers on Haiku used about 45% of the tokens and less than 10% of the cost. With all agents on the default model, a similar run cost about US$0.47.
- **How do I spend less?** Cheap models for the workers, small and clear tasks, and a short coordinator conversation (one spec per run). Every new agent pays again to load CLAUDE.md, the `bd prime` output (about 6 KB) and the task.
- **What coordination problems did you see?** One writer at a time in the default mode, tasks stuck In Progress after a crash (fix with `bd --actor implementer unclaim <id>`), parallel agents breaking each other's build, and wrong dependencies. In my runs the reviewer approved everything on the first round, but in real projects expect retries, and each retry costs tokens.
- **What is Gas Town? Did Beads come from it?** The other way around. Beads came first (Oct 2025). Gas Town (Jan 2026) is Steve Yegge's orchestrator for 20 to 30 agents at once, built on top of Beads. Both reached 1.0 in April 2026. In mid-September 2026 Yegge wrote that Gas Town had "effectively burned down": the agents kept finding more work and never converged, and he admitted he mostly used it to build Gas Town itself. The repo is not archived (about 19k stars) and a company called Kilo still offers a hosted version, but its own creator stopped using it.
- **How do you see blocked or forgotten work?** `bd blocked` lists blocked tasks, `bd list --status in_progress` shows claimed tasks, and `bd stale` (or the dashboard) helps find old ones. A stuck claim is released with `bd --actor <agent> unclaim <id>`, or taken over with `bd reclaim`. Also, after upgrading from bd 1.3.0 or earlier, the release notes ask you to run `bd recompute-blocked` once, because a bug could hide tasks from `bd ready`.
- **What tables are in the database?** About 30. The main ones: `issues` (one row per task, 56 columns: title, description, acceptance criteria, notes, status, assignee, close reason, timestamps), `dependencies` (one row per link, with a type: blocks, parent-child, discovered-from), `events` (created, claimed, updated, closed, with the actor), `comments` and `labels`. `ready_issues` and `blocked_issues` are SQL views: `bd ready` reads the first one. In the demo run the database had 101 Dolt commits and was 2.8 MB. You can open it yourself with the `dolt` CLI (`dolt sql -q "select * from issues"`, `dolt log`, `dolt diff`).
- **How is Dolt different from SQLite plus a JSON file?** Older Beads versions (0.x) used SQLite and JSONL, and syncing them was awkward. Since 1.0 it's Dolt only: every write is a commit (`bd history`, `bd diff`), it has branches and merges (`bd branch`, `bd vc merge`), and it merges cell by cell, so two agents changing different fields of the same task don't conflict. JSONL is now only for import and export.
- **Why random IDs instead of 1, 2, 3?** With sequential numbers, two agents (or two branches) both create task 10 and collide on merge. Random hash IDs like `shop-a3e` start at 3 or 4 characters and grow as the database grows, so collisions don't happen in practice.
- **Are people still using Gas Town and Gas City?** Gas Town: lots of attention (about 19k GitHub stars, growing) but its creator stopped using it in September 2026. Gas City (announced end of April 2026, MIT): much smaller, about 1.6k stars, but active, with new versions every few weeks (v1.5 now) and a small pre-seed startup hiring for a cloud product. Beads: about 29k stars and more than 40,000 npm downloads a month. The numbers suggest people keep the memory layer and are less sure about the big orchestrators. Community reaction to Gas City on Hacker News was mostly skeptical.
- **Doesn't Claude Code already do this?** Part of it. Claude Code has a task list with dependencies (Tasks), subagents, and an experimental agent teams mode with a shared task list. But those live in `~/.claude`, are tied to one Claude session, and only work with Claude. Beads lives in your repo, survives across sessions and machines, and works with any agent. They work well together: in the demo, Claude's subagents did the work and Beads kept the memory.
- **Why didn't you use Gas Town in the demo?** It's built for 10 or more agents working at the same time, with more setup. For a 15-minute talk, Beads plus a small Claude coordinator shows the core idea.
- **Where is the data? Is it in Git?** In a Dolt database in `.beads/embeddeddolt/`. Dolt is a SQL database with Git-style commits, so every change has history (`bd history <id>`). The database folder is git-ignored, so it's not in your normal commits. You share it with `bd dolt push`, which sends it to your Git remote under `refs/dolt/data`.
- **Which files does it use?** `.beads/config.yaml` (settings), `.beads/metadata.json` (which backend), `.beads/hooks/` (git hooks), the Dolt files inside `embeddeddolt/`, and, if you export, a `.jsonl` file with one issue per line as JSON. For the agents: `CLAUDE.md`, `AGENTS.md`, `.claude/settings.json` and a skill.
- **Can I run it without Dolt?** Yes, there is a no-db mode (`no-db: true` in `config.yaml`) that keeps only a JSONL file. You lose the history and the safe merges.
- **Can many agents write at the same time?** In the default embedded mode there is one writer at a time, that's why only the coordinator writes to Beads in the demo. For many writers, run Dolt in server mode.
- **What is `/coordinate`?** A custom Claude Code skill I wrote for the demo. It's a markdown file in `.claude/skills/`. Beads and Claude Code don't ship it. The two agents are markdown files in `.claude/agents/`.
- **How is this different from GitHub Issues?** Those are made for people and live outside the code. Beads is made for agents, lives in the repo, and knows what each task waits for. You can use both.
- **Is the dashboard part of Beads?** No. It's Bead Me Up, Scotty, a community project. Beads itself is only a command line tool. There are more than 30 community UIs.
- **Why not Claude Code Tasks?** It depends. If you only use Claude Code and the work fits in a few sessions, Tasks is enough and needs no setup. Beads lives in the repo and works with any agent, at the cost of an extra tool and a database. I'd test both on the same task before choosing.
- **So would you recommend Beads?** For some cases. It worked well for long work split into many small tasks, with a coordinator owning the list. For short, single-agent work, the setup and token cost may not pay off. My goal here is to show the trade-offs, not to pick a winner.
- **Do I need to learn all the bd commands?** No. bd init adds instructions and a Beads skill for the agent. You talk in plain English.
- **Which model did the agents use?** Haiku, to be fast and cheap. For harder work, use your default model.
- **What did it cost?** About 25 US cents in tokens for this demo.
- **Is it ready for real work?** There is a stable 1.x version, but it changes fast. Pick a version and read the release notes before you upgrade.

## Sources

- Dan Luu quoting Yegge on Gas Town "burned down" (Sept 15 2026): https://mastodon.social/@danluu/117274350235561296
- AINews roundup, Yegge shuts down Gas Town (Sept 17 2026): https://daily.dev/posts/ainews-reality-checks-on-ai-news-yegge-shuts-down-gas-town-databricks-60-astra-cost--dhamneos3
- gastownhall repositories (stars, Nov 2026): https://github.com/orgs/gastownhall/repositories
- Gas City research notes (June 2026): https://rywalker.com/research/gas-city
- Gas City job posting (pre-seed, cloud product): https://jobs.ashbyhq.com/gas-city/ec094539-d349-4858-8f04-aa38733836e4
- Beads architecture (Dolt, embedded vs server, hash IDs): https://www.mintlify.com/steveyegge/beads/concepts/architecture
- Beads FAQ: https://gastownhall.github.io/beads/reference/faq
- Gas Town and Beads 1.0, Gas City (Apr 3 2026): https://steve-yegge.medium.com/gas-town-from-clown-show-to-v1-0-c239d9a407ec
- Gas Town in the cloud, Gas City direction (May 2026): https://thenewstack.io/steve-yegges-ai-agent-orchestration-project-gas-town-comes-to-the-cloud-and-brings-the-wasteland-with-it/
- Gas City releases (v1.5.1): https://newreleases.io/project/github/gastownhall/gascity/release/v1.5.1
- Beads repository: https://github.com/gastownhall/beads
- Releases (v1.3.2, Oct 24 2026): https://github.com/gastownhall/beads/releases
- Community tools list: https://github.com/gastownhall/beads/blob/main/docs/community-tools.md
- Bead Me Up, Scotty: https://github.com/brendan-appstart/bead-me-up-scotty
- Claude Code task list docs: https://code.claude.com/docs/en/interactive-mode
- Claude Code agent teams (experimental): https://code.claude.com/docs/en/agent-teams
- Gas Town: https://github.com/gastownhall/gastown
- Gas City: https://github.com/gastownhall/gascity
- Gas Town releases: https://github.com/gastownhall/gastown/releases
- Steve Yegge's posts (Beads, Gas Town, Gas City timeline): https://blog.gascity.com/authors/steve/
- Gas Town review (tried it, kept Beads): https://tenzinwangdhen.com/posts/gastown-good-bad-ugly/
- npm downloads of @beads/bd: https://www.npmjs.com/package/@beads/bd
- Backlog.md: https://github.com/MrLesk/Backlog.md
- Taskmaster: https://github.com/eyaltoledano/claude-task-master
