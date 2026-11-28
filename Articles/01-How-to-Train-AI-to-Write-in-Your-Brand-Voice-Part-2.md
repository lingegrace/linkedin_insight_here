# How to Train AI to Write in Your Brand Voice (with Prompts and Examples, Part 2 of 2)

Linge Guo  
UCL, Oxford Alumna; Building me.

---

In my previous article, I talked about why AI-generated content often sounds like every other business, and why simply removing AI-sounding phrases or giving AI a generic brand voice guide doesn't solve the problem.

So, let's get practical.

If you want AI to write in your brand voice, where should you start? What information should you give it? What exactly should you ask it to extract? And how do you turn all of that into a writing Skill that actually works?

I'll walk you through the process I use, including the prompts, the things I look for, and how I test and refine the results. A bit of recap: {Part 1 fo 2}

## A "Humanization" Skill does not solve your problem.

As I increasingly navigate different prompts, employing AI for producton during workplace, I examine AI-generated things through two dimensions.

For example, AI written articles. Ps. It is so easy to distinguish an AI written article from a human one, and you can see many "mixing" traces (like mine lol).

1. Surface Language

If the content just sounds AI. So AI.

This dimension includes your brand's tone, personality, vocabulary, phrasing and communication habits. It determines whether the writing feels natural, recognisable and consistent with the way a brand communicates. Any person who reads a lot, did some research, can recognize it from a glance.

2.Business Context

This includes the business situation, the specific task, the industry, the product or service, the evidence available, the audience and the purpose of the communication.

To solve the Business Context problem, you can provide as much information as you can. I am referencing it to Karpathy's LLM Wiki. Think of it as building a knowledge base before asking AI to write, you are building a structured body of context that it can refer to. If you are creator like me, my secret sauce is that you can create your website, and your web becomes all the information compilation about you.

If you want to market your product through AI-generated stuff, to provide sufficient business context, here's a checklist you can find here:

Business reality, that forms most of your content
Supportive Evidence, to differentiate your content from others

But the harder one is the Language problem, and we all know that.

Imagine asking AI to write a marketing article.

You might give it a brand voice guide:

> "Write in a clear, confident and approachable tone. Use both short and long sentences. Don't sound overly promotional. Do sound professional but not avoid the use of jargon"

You might even provide examples of previous articles or paragraphs as few shots. The result could be fluent and consistent with your preferred tone. But does the model understand what the business actually does? Does it know which product capabilities matter for this particular article, how the industry normally discusses the problem, what claims can be supported, and what the intended reader needs to understand?

You need to Let LLM Extract the Language From Your Business Context, With Specific Few-Shots. You don't need to invent your brand voice from scratch. Let AI discover it from the way your business already communicates.

Here's a prompt you can use to extract your Business voice from the input you've given to AI.

```text
Based on the Business Reality and Supporting Evidence provided, extract the following language patterns and communication characteristics for this business:

1. Audience Language: The vocabulary, phrases, questions and expressions used by the target audience to describe their needs, problems and expectations.

2. Industry Insights: Industry-specific terminology, common expressions, communication conventions and ways practitioners discuss problems, products and outcomes.

3. Business-specific Expressions: Distinctive ways the business describes its products, services, capabilities, value propositions and differentiators. Preserve expressions that carry specific business meaning.

4. Branding & Communication Habits: The brand's personality and tone, expressed through concrete language patterns rather than generic adjectives.Recurring writing patterns, phrasing preferences, sentence structures and ways of explaining ideas across the provided materials.

5. Task, Purpose & Context: Identify how the above language patterns should be adapted to different business tasks, target audiences, communication objectives and channels.

For each dimension, provide specific language examples and practical writing guidelines. Base your findings on the supplied materials rather than inventing language patterns or making generic assumptions.
```

Then comes the trial and testing.
Ask the LLM to write several pieces of content using the extracted language patterns. Compare the outputs with your existing materials and with examples of writing that you actually like.

Don't just ask, "Does this sound human?"

Ask more specific questions:

Does it use the right industry language? Like xxx, xxxx, and xxx ?
Does it describe the product accurately? This sentence xxxxx does not ....
Does it sound like something this business (e.g. .... ) would genuinely say?
Does it explain things in the way the intended audience understands?
Which phrases feel generic, exaggerated or disconnected from the business context?

Notice that I would try to give a specific example every time I give AI feedback.

Here's what I would avoid as well : fixing every bad output with another instruction like "Don't use this word", "Never write this sentence structure", or "Avoid sounding too promotional".

You can keep adding restrictions forever, but that doesn't mean the model is learning what good writing actually looks like.

The goal is to turn repeated corrections into [reusable rules].

After several rounds of testing, look for patterns. What keeps going wrong? Is AI replacing precise industry terms with generic expressions? Is it exaggerating product benefits? Is it using vague subjects? Is it making claims without evidence?

Then extract the underlying rule and update your Skill.

For example, instead of simply saying "Don't use generic marketing language", define which claims need evidence, how the product should be described, which industry terms should be preserved, and how the business normally explains its value.

That's how you improve a Skill: not by endlessly adding prohibitions, but by turning tested observations into generalisable writing rules. → This is a classical AI-generated sentence, Not 'X", but "Y", have you noticed it ? ;)

## One little secret for Chinese writing ;)

For Chinese content, I have found that one surprisingly effective way to improve AI writing is to make the subject of each sentence explicit.

Chinese often allows subjects to be omitted when they are understood from context. But AI-generated Chinese can become particularly vague when it keeps switching between implied subjects, abstract concepts and unclear references.

So, ask a simple question about every sentence: Who or what is actually doing this?

If you're writing about a product, is the subject the product, the user, the company or the technology? If you're explaining a process, who performs the action? If you're making a claim, whose perspective does that claim represent?

Once the subject is clear, the audience perspective and the meaning of the sentence often become much clearer too. This is my secret sauce for making AI-generated Chinese content less vague and more natural.

Building a distinctive AI writing Skill is about giving it enough business context to understand what it is writing, extracting the language patterns that genuinely belong to that context, and testing those patterns until they become reusable rules.

Stop telling AI what not to sound like. Start shaping it towards what your business actually sounds like.

---

Original: https://www.linkedin.com/pulse/how-train-ai-write-your-brand-voice-prompts-examples-part-linge-guo-penac
