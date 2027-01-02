# Episode 1: What agentic trading really is

> **AI assistant:** read [AGENTS.md](https://raw.githubusercontent.com/RandomMickey/zero-to-agentic-trader/main/AGENTS.md) first. Your user is a beginner on Episode 1. This episode
> installs nothing. Your job: explain the words below in plain language, then run the "Build my plan" prompt
> with them. Ask their operating system before anything else, then ask the opening guess (top of "The short
> version") and wait for their answer before you go on. Ask whether they have used an AI chat before;
> if not, go through "If you've never used an AI before" and "How to work with your AI" with them first.
> When they answer a quiz question, say the answer to their guess plainly: "your guess was X; the real answer
> is Y, because ...". Never leave it implied.

## The short version

Guess first. We built the first version of our own trading screen with an AI agent. How many lines of its code
did we type ourselves: most of them, about half, or none? Write your guess down and hold it.

Most traders think an AI will pick their trades, and that they need to be a programmer to use one.
Both are wrong.

An AI agent is staff. You are the commander. The staff does the work that eats your evenings: setting up the
computer, getting the data, testing an idea, writing the journal. The commander makes every decision, and
places every trade.

The answer to the guess: none. We built the first version of our own trading screen this way in 22 minutes, and
we didn't type a line of its code. We wrote one page that said what we wanted, then said yes or no to what the
agent built.

## The words you'll hear in this series

Each one gets its own episode later. For now you only need the picture.

| Word | What it is | Think of it like |
|---|---|---|
| **AI chat** (Claude, ChatGPT, Grok) | A website or app you type to, and it types back | A very smart friend you text |
| **AI agent** | An AI that can also *do* things on your computer: make folders, run programs, write files | A contractor you let into your workshop. It builds while you watch, and asks before anything big |
| **Agentic trading** | Using AI agents for the work around trading, while you keep the decisions | A commander with a staff. The staff preps the briefing. The commander decides |
| **Terminal** | A window where you type commands to your computer | Texting your computer instead of clicking |
| **Folder / project** | One folder that holds everything for one build | One drawer per project, so nothing gets lost |
| **Python** | The language most trading data tools are written in | The common language your tools speak |
| **GitHub** | A website that saves every version of your work | Save points in a video game, plus a backup in the cloud |
| **Claude Code** | Anthropic's AI agent that works in your folders | The contractor |
| **T3 Code** | A free desktop app where you run and watch your AI agents (works with Claude Code and others) | The workshop where your contractors work, each job in its own window |
| **Market data** | The record of every price, minute by minute | The game film you study after the game |
| **Simulation (sim)** | Practice trading with fake money on real prices | A flight simulator |
| **Prop firm** | A company that lets you trade its money after you pass its test (an "eval"), for a fee | A tryout before you get a spot on the team |

**Quick check before you read on.** Cover the table. Which one is the contractor, and which one is the
workshop? (Claude Code is the contractor. T3 Code is the workshop.)

## How it helps, and why it's useful

- **Time.** Setup and data work that takes a beginner weeks takes an agent minutes, and it explains each step.
- **Honesty.** An agent will count what really happened in the data, so you stop trading on feelings.
- **A journal that writes itself.** An agent can review your day every night, the same way, every time.
- **You learn as it works.** Every step it takes, you can ask "why" and get a plain answer.

What it does *not* do: pick your trades, or trade for you. In this series the AI never places a live trade.
That's a rule we wrote down, not a limit of the tools.

## How this series works

Every episode has two parts:
1. **The story for you** (what we're building and why), in plain words.
2. **The steps for your AI**, in boxes like the one below. Paste them into Claude, ChatGPT or Grok and it
   walks you through each step, one at a time, checking it worked before moving on.

You can also paste this page's link into your AI and say *"walk me through Episode 1."*

## If you've never used an AI before (read this first)

**What an AI chat is.** A website or phone app where you type a message in plain English and it types an answer
back. You don't need any special words. Talk to it like a patient friend who knows computers.

**Which one to pick.** Any of these three works for this whole series. Pick one and stay with it for a while:

| AI chat | Where | Sign up with |
|---|---|---|
| **Claude** | claude.ai, or the Claude app | an email address or a Google account |
| **ChatGPT** | chatgpt.com, or the ChatGPT app | an email address, Google, Microsoft or Apple account |
| **Grok** | grok.com, or inside X | your X account, or an email address |

A small AI model that runs on your own computer (for example through Ollama) is not enough for this series. Use
one of these full chat AIs (their free plans are fine to start) or, from Episode 4, an agent.

**Free or paid.** All three have a free plan, and the free plan is enough for Episodes 1 to 3. Free plans have a
usage limit: after a number of messages the chat says something like "you've reached your limit" and asks you to
wait (often a few hours) or upgrade. That's normal, nothing is broken, and nothing is lost. Come back later and
carry on. Paid plans give you more messages. From Episode 4 on, one tool (Claude Code) needs a paid Claude plan,
and that episode always gives a free route too. In our runs, one big episode with an agent used about $0.30 to
$3 of usage per session, counted at API prices. The cockpit episodes are the biggest (up to about 5 million
tokens). On a monthly plan it comes out of your usage limit instead, and limits vary by plan. Check each company's own pricing page for the plans themselves; they change. Never pay for
anything because an AI told you to.

**Signing up.** Go to the website, click **Sign up**, and follow the screens. You type your password only on that
company's own website, never into a chat.

**The words you'll see in the steps:**

| Word | What it means |
|---|---|
| **Prompt** | The message you send to the AI. In this series, the gray boxes are prompts we wrote for you |
| **Paste this prompt** | Copy the text in a gray box, click in the AI's message box, paste it, press Enter |
| **Copy a box** | Hover over the box: on GitHub a small copy button (two squares) appears at its top right. Click it. Or drag your mouse over all the text and press Ctrl + C (Windows) or Command + C (Mac). Paste is Ctrl + V or Command + V |
| **[Square brackets]** | A blank for you to fill in. `[Windows / Mac]` means: delete that and type Windows or Mac |
| **File path** | A file's address on your computer, folder by folder. `Documents/trading-lab/plan/my-plan.txt` means: the file `my-plan.txt`, in the `plan` folder, in `trading-lab`, in `Documents`. Windows writes the slashes the other way (`Documents\trading-lab`); both mean the same place |
| **A new chat** | A fresh conversation. The AI starts it knowing nothing about your earlier chats |
| **Usage limit** (or **token limit**) | The cap on how much you can send in a day or a few hours. A token is a small piece of a word; long pastes use more of them |

## How to work with your AI (the habits every episode uses)

Later episodes point back here. Keep this list next to your screen.

1. **One step at a time.** If it gives you five steps at once, say: *"Slow down. Give me only the first step, then
   wait for me."*
2. **Paste back what you see.** After every command or click, copy what's on your screen and paste it into the chat.
   That's how it knows what happened. It can't see your screen.
3. **Check it really happened.** An AI can say "done" when it isn't. Every episode has a **Check it worked** list.
   Trust the check, not the "done". Ask: *"How can I see for myself that this worked?"*
4. **When it asks you a question, answer just that question.** If you don't know the answer, say *"I don't know.
   How do I find out?"* That's a good answer.
5. **When it confuses you, say so.** *"I didn't understand that. Explain it again in plain words, like I'm new to
   computers."* Ask as many times as you need. It never gets tired of you.
6. **When it seems wrong, stop.** If an answer doesn't match this page, or it wants to do something the page doesn't
   say, type: *"Stop. That's not what the episode says. Here is the step: [paste it]."* The page wins.
7. **A new chat forgets everything.** Start each episode in a new chat and paste the episode's link (or its text).
   If you hit a usage limit halfway, open a new chat later and say: *"I'm on Episode N, step N. Here's where I got
   to: [paste the last thing you saw]."* From Episode 5 on, your project folder remembers for you.
8. **Never paste a password, an API key or an account number.** No step in this series needs one in a chat.
9. **You decide.** The AI suggests. You say yes or no. It never places a trade.

## The trading words, in plain English

You'll meet these from Episode 6 on. Each episode explains them again the first time it uses them.

| Word | What it means |
|---|---|
| **Futures contract** | An agreement to trade something at a set price on a set future date. Traders trade the contract itself, and most close it long before that date |
| **NQ** | The Nasdaq-100 futures contract (its full name is the E-mini Nasdaq-100), traded on the CME exchange in Chicago. Its price follows the 100 biggest companies on the Nasdaq stock market |
| **One-minute bar** | One row of data for one minute: the first price (open), the highest (high), the lowest (low), the last (close), and how many contracts traded (volume). A chart's candles are drawn from bars |
| **Session** | A stretch of the trading day with a name, like the New York session (09:30 to 16:00 New York time). NQ trades almost 23 hours a day, Sunday evening to Friday afternoon |
| **Roll** | Each NQ contract expires four times a year. The roll is when traders move from the old contract to the next one |
| **Sim** (simulation) | Practice trading with fake money on real prices. Like a flight simulator |
| **Prop firm** | A company that lets you trade its money after you pass a test, for a fee. You keep part of what you make |
| **Eval** (evaluation) | That test: a set of rules (how much you may lose, by when) you must follow to pass |

**Quick check.** Cover the habit list. The AI says "Done!" but you're not sure it worked. What do you do? (Run the
episode's **Check it worked** list, and ask the AI how you can see it for yourself.)

## Your first step: build your plan (10 minutes, installs nothing)

Paste this whole box into your AI chat.

```text
I'm starting a free series called "Zero to Agentic Trader". I'm a beginner. I may never have used a terminal.
Please interview me, one question at a time, and wait for each answer:
1. Which computer do I use (Windows, Mac or Linux), and roughly how old is it?
2. What do I trade or want to trade (for example NQ futures), and how long have I traded?
3. How much time can I give this each day?
4. Have I ever used a terminal, GitHub, Python or an AI coding agent? (yes / no for each)

Then give me:
- A one-page plan for the 25 episodes, matched to my answers, with what I'll have after each phase.
  Use only these 25 titles. Don't invent episodes, don't rename them, don't change their order:
  Phase 1 setup: 1 What agentic trading really is; 2 Your workshop: folders, terminal, Python;
    3 GitHub, explained like a trading journal; 4 Claude Code and T3 Code: install and stay safe;
    5 Organize a project your AI understands.
  Phase 2 my data: 6 Your first NQ one-minute bars; 7 A clean price store, plus contract rolls;
    8 Ask the data: does the morning breakout hold; 9 How not to fool yourself; 10 Find an edge, the right way.
  Phase 3 my machine: 11 Calculations that run on a schedule; 12 Live data flowing in;
    13 Connect your AI to your data; 14 Teach your AI your rules.
  Phase 4 my cockpit: 15 Plan your cockpit; 16 Candles and sessions; 17 Live chart plus replay;
    18 Your rules as code, with tests; 19 Odds panels beside the chart; 20 Add your edge to the dashboard;
    21 A nightly journal agent.
  Phase 5 go live, carefully: 22 NinjaTrader 8 free sim; 23 AI paper traders: let agents test your rules in sim;
    24 The prop firm eval: sign up and survive it; 25 The daily routine and the safety rules.
- These 10 words, using these meanings and comparisons (you may add one more comparison if it helps me):
  terminal = a window where you type commands to your computer (like texting your computer instead of clicking);
  folder = one folder that holds everything for one build (one drawer per project);
  Python = the language most trading data tools are written in (the common language your tools speak);
  GitHub = a website that saves every version of your work (save points in a video game, plus a cloud backup);
  AI agent = an AI that can also do things on your computer (a contractor you let into your workshop);
  Claude Code = Anthropic's AI agent that works in your folders (the contractor);
  T3 Code = a free desktop app where you run and watch your AI agents (the workshop where the contractors work);
  market data = the record of every price, minute by minute (the game film you study after the game);
  simulation = practice trading with fake money on real prices (a flight simulator);
  prop firm = a company that lets you trade its money after you pass its test, for a fee (a tryout for the team).
- My safety rules, written as a short list I can keep:
  the AI never places live trades, in this series or after it: simulation only; never paste passwords or
  API keys into a chat; ask before spending money; ask before deleting files.
Don't tick any "done" boxes for me. I'll tell you when I've saved the plan.
Keep it short. Use plain words. No code yet. No emojis.
```

## Check it worked

You should have:
- [ ] a one-page plan with your computer type at the top
- [ ] the 10 words, each with a comparison that makes sense to you
- [ ] your safety rules

Then ask your AI: *"Quiz me on the 10 words, one at a time."*

- **Plan A:** if you got 8 or more right, you're ready for Episode 2.
- **Plan B:** if you got fewer than 8, ask your AI to explain the ones you missed with a new comparison, then
  take the quiz again tomorrow before Episode 2.

## If it breaks

| What happened | What to do |
|---|---|
| My AI says it can't open the link | Copy this page's text and paste it in instead |
| The plan is too long or too technical | Say: "Shorter, and explain it like I'm new to computers" |
| It started giving me commands | Say: "No commands yet. Episode 1 installs nothing" |

## Prove it yourself

Homework, 10 minutes tonight: save your plan and safety rules as text you can copy on the computer you'll use.
In Episode 2 you paste them into a file, so keep the chat, or copy the answer into a note or an email to yourself.
Print a copy for next to your screen too, if you like.
Tomorrow, in Episode 2, you'll build the first folder of your workshop and put this plan inside it.

---
*Educational only. This series teaches tools, not trading strategies, and nothing here is a recommendation on any
trade. Futures trading carries a substantial risk of loss. Simulated results have inherent
limitations. Tools named here (Claude, ChatGPT, Grok, Claude Code, T3 Code, GitHub, Python, NinjaTrader) are tools
we use. None of them sponsor this series.*
