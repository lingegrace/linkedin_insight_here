# What Is an AI Agent? Why 2026 Is the Year AI Started Acting for Us

Linge Guo  
Published November 8, 2026

Signals Across Markets | November 7, 2026 | Part 1 of 3

## TL;DR

- AI is changing form. It is moving from a chatbot that answers to an agent that acts for you, inside phones, browsers, glasses and work software.
- Software is the first industry being rebuilt. Agents now open more than a third of code changes on GitHub, and software pricing is moving from per-person seats to pay-per-use.
- The new divide is who has an agent. Young people and professionals use agents far more than older people and manual workers, and young people trust AI less even as they use it more.
- Agents are also why AI spending keeps climbing: they use many times more AI per task than a chatbot does.

In September, Amazon blocked a shopper from its website. The shopper was Muse, the personal AI agent Meta had launched less than two weeks earlier to browse, fill in forms and buy things for its users. Amazon's explanation was that agents "should operate openly and respect service provider decisions about whether or not to participate" (Implicator).

That small dispute captures the biggest change in AI this autumn. AI is moving from a chat window that answers questions to an agent that acts on our behalf, inside phones, browsers, glasses and the software we work in. Our role is moving from asking to delegating and approving. That raises social questions the chatbot era never had to face: who gave consent, who has an agent at all, and whose work changes first.

## What is the difference between an AI agent and a chatbot?

A chatbot waits for a question and replies. An agent receives a goal, makes a plan, uses tools such as a browser, an app or a payment account, and keeps working until the goal is done. It checks back with a human only when needed.

### How does an agent actually work?

The core idea is simple. Take a large language model (LLM), give it tools such as a browser, a search engine, an app or a payment account, and put both inside a loop:

```python
while the task is not done:
    the model reads the current context and decides the next step
    if the model needs a tool:
        run the tool and append the result to the context
    elif the model judges the task complete:
        return the final result and exit the loop
```

The "context" is everything the model can see at that moment: the goal, its own earlier reasoning, and every tool result so far. In each round the model thinks, acts, observes the result, and thinks again. Researchers call this pattern ReAct, short for Reasoning + Acting, after a 2022 paper by researchers at Princeton and Google (Yao et al., arXiv).

Take a simple task: book a taxi to the airport for a 9 a.m. flight. The agent reasons that it needs the departure time, opens your email, finds the booking, opens a ride app, works out when to leave, books the car and stops. A chatbot would have explained the steps and left the doing to you.

The loop also explains two points later in this article. The context grows with every round, so the model rereads more text each time, which is why one agent task can use many times more computing than a single chatbot reply. And every round is another chance to make a mistake, which is why agents still hand control back to a human at key steps such as paying.

The product launches of the last three months all point this way. Meta's Muse runs in its own virtual machine, browses the web and negotiates for its user. Mark Zuckerberg made the promise directly: "Everyone will have an exceptionally capable personal agent that understands you, your goals, and everything you care about" (AP via News4JAX). At its DevDay, OpenAI introduced Dots, always-on agents that keep working in the background toward goals you set.

Sam Altman described each one as "an AI helper that always has your back" (The Hill).

The models are now built for this kind of work. Anthropic presents its newest models by how long they can work unattended and how well they operate a computer, and it designed its small Haiku model to run as a "subagent" inside larger systems (Anthropic). The chatbot is becoming one layer of a system that does things.

## Where does AI live now, if not in the chat window?

AI is spreading out of the app and into the places we already are. Meta announced at Connect that Muse will come to its glasses, to the Mac, and even get its own email address (TechCrunch). Apple's Gemini-based Siri now understands personal context from photos, mail and messages.

For many people, AI now arrives without being chosen. In the Reuters Institute's six-country survey, 57% had seen AI-generated answers in search results in the past week. The authors conclude that "AI systems are becoming information intermediaries" (Reuters Institute). I find this the most important shift. Using AI used to be a deliberate act, and it is turning into infrastructure people pass through without noticing.

## What happens to software when agents do the work?

Software is the first industry being rebuilt around agents, starting with the people who write it. Satya Nadella said that agents now open "more than 1/3 of all PRs" on GitHub, the proposed code changes developers submit for review (Microsoft earnings call via The Motley Fool).

More code does not automatically mean more finished work. A Harvard study of 718 firms found that teams using coding agents produced more code and more pull requests. The number of tasks actually completed did not change significantly, and the time to review and merge code went up (Let's Data Science). The bottleneck has moved from writing to judging. Replit's CEO Amjad Masad said it plainly: "You need human judgment; you need taste" (TechCrunch).

The business of software is changing with it. For twenty years, companies paid for software per person, per seat. Nadella says Microsoft is "expanding from per seat subscriptions to include consumption", charging for how much the AI does (The Motley Fool). Start-ups such as Ema put agents on top of existing HR and finance tools and charge per completed task. Ema's CEO says the old apps "are mostly becoming like a database" underneath (TechCrunch).

When software is paid for by the task, the user starts to look less like a person with a licence and more like a manager of digital workers.

## Who gets an agent, and who gets left out?

The new divide is about who has an agent at all. Access to a chatbot no longer separates people. The Reuters Institute found that 26% of 18–24-year-olds had used an AI agent for a real task in the past week, compared with 7% of people over 55. Weekly AI use was 64% among professionals and 45% among people in elementary occupations (Reuters Institute).

Young people are also the group whose jobs feel the change first, though not through layoffs. Stanford's Digital Economy Lab finds that employment of 22–25-year-olds in AI-exposed jobs has fallen further behind expectations. The authors note the change "appears to operate primarily through reduced hiring of young workers rather than increased separations" (Stanford Digital Economy Lab). The same generation that uses agents most is finding fewer entry-level doors open.

That is a quieter kind of exclusion than mass layoffs, and easier to overlook.

Trust is not keeping pace with use either. Among 18–24-year-olds, net trust in ChatGPT fell 13 points in the Reuters Institute survey. People are delegating more to systems they trust less.

## Why do agents matter for the AI capex debate?

Agents are also the missing piece in the question many people are searching this month: "is AI capex paying off?" A chatbot answer takes one pass through a model. An agent plans, searches, checks its work and tries again, and every step uses more computing power. Google's models now process "nearly 32 billion tokens per minute, more than four times what we processed a year ago," according to Sundar Pichai (9to5Google).

Microsoft's CFO says "customer demand continues to exceed available supply" (Microsoft).

So the shift from chatbot to agent helps explain why AI spending is not slowing down. Whether that spending pays off for everyone who funds it is a separate question, which Part 3 takes up.

## What are the skeptics saying?

The strongest skeptical point is that agents still work best in one domain, which is code. Microsoft's CFO Amy Hood said adoption "will be a slower move outside of coding" (The Motley Fool). Enterprises are also cautious buyers. Madrona's research found that fewer than half of AI pilots reach full deployment, and that "switching costs are lower and the re-evaluation cadence is relentless" (TechCrunch).

The fear of mass AI layoffs may also be overstated for now. In October, US employers cited AI for the fewest job cuts of any month this year, and Challenger, Gray & Christmas reports that "the reasons employers give have shifted from technology to the economy" (Challenger).

Resistance is also becoming institutional. Amazon is defending its platform against outside agents. New York has passed a law that bans "unsafe AI companion features" for minors, such as chatbots pretending to be human (PPC Land). Cities from Memphis to San Francisco are debating pauses on new data centers (WCAX). Society is starting to write rules for AI that acts.

## What should we watch next?

1. Agents outside coding. Watch for real use in customer service, HR, shopping and travel, beyond demos.
2. Platform rules for agents. Who lets agents in, who blocks them, and whether agents must say they are AI.
3. Entry-level hiring. Whether graduates in AI-exposed fields keep finding fewer openings.
4. The agent divide. Whether agent features spread to older and lower-income users, or whether the age and job gap widens.

Agents are where the chatbot era turns into a question about delegation.

Have you handed a real task to an AI agent yet, and did you trust the result? I would love to hear your experience in the comments.

Part 2 looks at China, where platforms are racing to build personal agents while most users still treat AI as a smarter search box. Part 3 asks the money question: is AI capex paying off, and has the AI bubble already burst in China?

Subscribe to Signals Across Markets, and tell me where I got it wrong.

---

## Sources

1. Implicator, "Amazon blocks Meta Muse shopping agent," Sep 2026. https://www.implicator.ai/amazon-blocks-meta-muse-shopping-agent/
2. AP via News4JAX, "Meta launches personal AI agent Muse," Sep 8, 2026. https://www.news4jax.com/business/2026/09/08/meta-launches-personal-ai-agent-muse-emphasizes-safety-and-privacy/
3. The Hill, OpenAI always-on AI agents at DevDay, Sep 29, 2026. https://thehill.com/policy/technology/openai-sam-altman-always-on-ai-agent/amp/
4. Anthropic, News. https://www.anthropic.com/news
5. TechCrunch, "Everything new coming to Meta's AI agent Muse," Sep 23, 2026. https://techcrunch.com/2026/09/23/everything-new-coming-to-metas-ai-agent-muse/
6. Reuters Institute, Generative AI and News Report 2026, Oct 29, 2026. https://reutersinstitute.politics.ox.ac.uk/generative-ai-and-news-report-2026-standalone-tools-information-infrastructure
7. The Motley Fool, Microsoft Q1 FY2027 earnings call transcript, Oct 28, 2026. https://www.fool.com/earnings/call-transcripts/2026/10/29/microsoft-msft-q1-2027-earnings-call-transcript/
8. Let's Data Science, Harvard study on AI coding agents, Oct 22, 2026. https://letsdatascience.com/news/harvard-study-finds-ai-coding-agents-raise-code-volume-not-o-ea78729b
9. TechCrunch, "Replit's CEO says the future of work is the self-driving company," Oct 16, 2026. https://techcrunch.com/2026/10/16/replits-ceo-says-the-future-of-work-is-the-self-driving-company/
10. TechCrunch, "Ema raises $77M as AI starts eating into enterprise software and services," Sep 23, 2026. https://techcrunch.com/2026/09/23/ema-raises-77m-as-ai-starts-eating-into-enterprise-software-and-services/
11. Stanford Digital Economy Lab, Canaries update, Aug 12, 2026. https://digitaleconomy.stanford.edu/news/canariesaug26/
12. TechCrunch, "Startup ARR is less secure than ever, new research shows," Sep 3, 2026. https://techcrunch.com/2026/09/03/startup-arr-is-less-secure-than-ever-new-research-shows/
13. Challenger, Gray & Christmas, October 2026 job cuts report, Nov 5, 2026. https://www.challengergray.com/blog/october-layoffs-at-three-year-low-seasonal-hiring-plans-up-26/
14. PPC Land, New York law on AI companion chatbots for minors, Oct 28, 2026. https://ppc.land/hochul-signs-law-barring-human-posing-ai-chatbots-for-under-18s/
15. WCAX, Memphis data center moratorium vote postponed, Oct 7, 2026. https://www.wcax.com/2026/10/07/data-center-moratorium-vote-postponed-after-fight-protests/
16. 9to5Google, Alphabet Q3 2026 results, Oct 28, 2026. https://9to5google.com/?p=734922
17. Microsoft, FY27 Q1 earnings call, Oct 28, 2026. https://www.microsoft.com/en-us/investor/events/fy-2027/earnings-fy-2027-q1
18. Yao et al., "ReAct: Synergizing Reasoning and Acting in Language Models," arXiv, Oct 2022 (ICLR 2023). https://arxiv.org/abs/2210.03629

---

Original: https://www.linkedin.com/pulse/what-ai-agent-why-2026-year-started-acting-us-linge-guo-hmusc