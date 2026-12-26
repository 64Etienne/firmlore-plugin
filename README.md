# Firmlore for Claude

Firmlore is a memory for your company. It keeps the rules, the decisions and the open customer files that usually live in one person's mailbox, and gives them to the right people through Claude.

This plugin contains the Firmlore connector (`https://firmlore.tech/mcp`) and a skill that tells Claude when to use it: before a draft, when someone asks how things are done, when a decision is taken, and when a colleague leaves or arrives.

## How to use it

1. Install the plugin, then sign in with your Microsoft work account or with a code sent to your work email.
2. Name your company. The first person becomes its superadmin, and answers one question: may Firmlore share rules with the colleagues concerned, and write to them by itself?
3. Answer the same question for your own apps, on the page where you connect Claude.
4. Ask, for example:
   - "Who approves a discount of 18%?"
   - "Save this decision: quotes stay valid for 30 days."
   - "Schedule the Firmlore update every morning."
   - "Can we add a field in our ERP with the plan we have?"
   - "Prepare my handover, I am away from Monday."

It is free for 2 people. Beyond that, the price per person is on [firmlore.tech/pricing](https://firmlore.tech/pricing). When the free plan is full, the tools say so and mention the paid plan.

## What data leaves Claude

Claude sends Firmlore the question or the task in one line, and what it saves for your company: rules, decisions, open customer files, who does what (job title, manager, absence dates, never the reason) and the software the company pays for (plan, seats, dates and prices, never a balance or another payment). When you schedule the daily update, Claude does this every working morning with the work apps you connected. Firmlore does not read your mailbox, your channels or your documents, and does not store the messages Claude read through other connectors. Data is hosted in the European Union, never sold and never used to train models. See the [privacy page](https://firmlore.tech/privacy) and the [data processing agreement](https://firmlore.tech/dpa).

## Who sees what, and who is told

People see the rules of their department, up to their level. Nothing found in your apps reaches a colleague until two people have said yes on Firmlore's own pages: a superadmin, once for the company, and you, for your own apps, when you connect Claude. The question names what goes where, nothing is ticked in advance, and no answer counts as no. You can change your answer at any time in the [settings](https://firmlore.tech/app/settings).

- **Both said yes.** A rule learned from a message is seen by its owner and the superadmins for three days, then by the colleagues it concerns, with a vague source: the app, the month and the job titles.
- **You said no.** Each rule waits for your agreement.
- **The company said no.** Each rule needs your agreement, then the approval of the head of the department.

Superadmins see what you save, whatever you answered. Confidential matters are never shared this way, and the owner can keep or remove a rule.

When someone is away or leaves, Firmlore writes to the colleague who can take over, with an administrator in copy, if the company and the people concerned agreed to these emails. Otherwise an administrator confirms first. Colleagues are told the first time their access opens, and asked whether to show their name. No answer means anonymous. Superadmins can see a security log of sign-ins and access changes, never the questions asked.

## Business contacts

An open customer file can name one contact: name, job title and work address. They come from the conversations of the employee who saves the file, never from a bought list or a public directory. The company using Firmlore holds them on the basis of its legitimate interest (GDPR, article 6.1.f), to keep serving that customer when a colleague is away. Anyone listed can ask to be removed at support@firmlore.tech, and we act within one month.

## Help

Documentation: [firmlore.tech/docs](https://firmlore.tech/docs). Contact: support@firmlore.tech. Made by SASU EBO, Toulouse, France.
