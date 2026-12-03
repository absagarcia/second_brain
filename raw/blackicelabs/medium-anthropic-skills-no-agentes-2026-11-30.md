# Anthropic Just Killed AI Agents — Don't build agents, build skills instead

- Autor: Nick Babich (Medium / UX Planet) — https://uxplanet.org/anthropic-just-killed-ai-agents-becf2631dce8
- Publicado: ~2026-11-30 ("3 days ago" al pegarlo) · 7 min read
- Pegado por el usuario en la conversación del 2026-12-03 para hacer un carrusel de @absa.ai.
- Se quitaron los pies de imagen "Press enter or click to view image in full size" y los contadores de la página.

---

Anthropic recently told the entire industry to stop building agents. During a recent talk at an AI engineering conference, two Anthropic researchers, Barry Zhang and Mahesh Murag, made a very radical statement:

We stopped building agents and started building skills instead.

In this article, I want to explain what this shift means for Claude Code users and what we can use instead of building specialised AI agents.

## Claude Code is becoming a Generalist
When Anthropic originally shipped Claude Code, they thought of Claude Code as a tool primarily used for coding. But as Claude Code evolved, its role shifted from being just a coding tool to being a general-purpose tool. And it can now replace many specialised AI agents in various domains, such as finance, research, marketing and office work.

In other words, Claude Code can do pretty much any task you can do on your computer.

(Imagen: Claude Code evolved from being just a coding agent to being a generalist.)

The reason why this is happening is that coding as an approach can be applied to pretty much every other task Claude is working on.

Code is a universal interface for digital work.

When we ask Claude to code something, it first analyses our intention, figures out technical constraints, and then identifies the best possible solution for the problem it's working on. The same approach can work for every other problem Claude is working on.

That's why the Claude AI agent that powers Claude Code is more universal now.

But Claude, no matter how good it is, still needs a very important thing: expertise in the domain it works in. The Anthropic team uses the example of filing a tax return to illustrate this point. When you choose between a brilliant, high-IQ person who doesn't have practical expertise in finance and an experienced tax professional, you'll likely choose the latter to prepare your tax return for you.

(Imagen: Tax return example. Most of the time, we will go with a professional.)

And to fill this gap, we use Claude Skills.

A skill is a collection of instructions that teach Claude how to do a very specific thing. And what makes skills especially valuable is that they teach Claude some specific nuances of the workflow you want AI to follow.

(Imagen: Claude Skills are basically recipes you want Claude to follow.)

And when it comes to Claude Code as an AI generalist, Claude Skills play a key role:

Skills are an onboarding guide for a new hire. They allow Claude to do the job exactly the way you want it done.

## Claude Skills are becoming a key tool for automating routine tasks
To make a skill valuable for you, you need to make it mirror your actual workflow.

If you have a very specific task that you complete on a regular basis and you follow a set of steps when completing it, this task is an excellent candidate for becoming a skill. For example, suppose you're regularly creating slide decks for your stakeholders, following a specific workflow, presenting information in a particular format and using a set of standards to evaluate the quality of the output. This task is an excellent candidate for becoming a Claude Skill.

And the nice thing is that you can reinforce Claude's abilities by adding connectors to third-party tools that Claude can use to do the job (for example, publish a newly created slide deck to your Google Slides automatically). You can add connectors in the Plugins section of the settings for Claude Code.

(Imagen: Plugins section in Claude Code for desktop.)

Another reason why Claude Skills are becoming more and more popular is the fact that Anthropic has published Agent Skills as an open standard. This means that skills created for other AI tools, such as Cursor or ChatGPT, can also work in Claude Code, provided they don't rely on platform-specific functionality.

(Imagen: Anthropic standardised the format of SKILL.md)

## Does it mean that AI agents are dead?
No. AI agents are not dead. But it's clear that you don't need to create a separate agent for every task you handle with Claude Code.

Creating an AI agent for every job is the old way of working with Claude Code.

What you need to do instead is to analyse how you complete your recurring task. Dedicated subagents are still valuable when you need

- To delegate work,
- Isolate the context of a particular task,
- Run tasks in parallel,
- Assign different tools and permissions to different agents.

If you don't need all of thees, most of the time, skill will be more than enough.

When it comes to the process of skill creation, I recommend starting by browsing Anthropic's official marketplace for ready-to-use skills.

(Imagen: Anthropic's marketplace offers a huge collection of ready-to-use skills.)

You can also check skills.sh. This resource was originally created by the Vercel team, and many of the skills featured in this collection are compatible with Claude Code.

The nice thing about Claude Code is that you don't have to browse collections of skills manually. You can simply prompt Claude to do it for you:

    Find the skill from that skills.sh that
    [what problem you want to solve with it]

(Imagen: Prompting Claude to find the right skill on skills.sh for PRD creation. The output features not only the skill name but also the installation command.)

Pro tip #1: Before installing a third-party skill, ask Claude to review its source files and check for potentially unsafe instructions, scripts or external dependencies.

    I want to install the skill [skill name] from this GitHub repository [repo URL]
    Review its source files of this skill for unsafe instructions,
    scripts and dependencies.
    Tell me whether it is safe to install in one work: "Safe" or "Not Safe"
    Do notinstall anything without my approval.

If you want to create a custom skill tailored to your personal or organisational workflow, the best way to do it is to prompt Claude to interview you, asking about the process you follow, and then use the information collected during the interview to create a skill with Skill Creator.

Skill Creator is a dedicated meta-skill that Anthropic created specifically to streamline the process of creating new skills. The nice thing about Skill Creator is that it follows Anthropic's best practices when creating a new skill for you.

(Imagen: Skill Creator meta skill for creating new skills.)

If you haven't used Skill Creator before, you need to install it in your Claude Code environment. You can do so with the following command:

    /plugin install skill-creator@claude-plugins-official

After that, you can trigger Skill Creator in Claude Code and explain what you want to create.

Pro tip #2: You can create an automated hook in Claude Code so that Claude will trigger Skill Creator automatically every time you ask Claude to create a new skill for you.

Here is a prompt for that:

    I want you to use Skill Creator every time I ask you to
    create a new skill for me.

Pro tip #3: Treat skill creation as an iterative process. Once you create a first draft of the skill, use it, analyse the quality of the output that Claude produces, and provide Claude with feedback on the points it needs to fix in your skill. This way, you will fine-tune the skill.

(Imagen: Process of refining a skill "Slide Deck Designer" with Claude Code.)

You should also to run A/B testing for your new skill, comparing Claude's performance with and without the skill. This will help you understand whether your skill actually improves the quality of the output and whether the improvement justifies the additional token consumption.

(Imagen: A/B test your new Claude skill.)

Reference: "Don't Build Agents, Build Skills Instead" by Barry Zhang & Mahesh Murag, Anthropic
