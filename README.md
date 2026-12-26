# Firmlore for Claude

Firmlore is a memory for your company. It keeps the rules, the decisions and the open customer files that usually live in one person's mailbox, and gives them to the right people through Claude.

This plugin contains the Firmlore connector (`https://firmlore.tech/mcp`) and a skill that tells Claude when to use it: before a draft, when someone asks how things are done, when a decision is taken, and when a colleague leaves or arrives.

## How to use it

1. Install the plugin: in Claude, open the plugins page and search for Firmlore; in Claude Code, type `/plugin directory`. Then sign in with your Microsoft work account or with a code sent to your work email.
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

Claude sends Firmlore, at `https://firmlore.tech/mcp` and nowhere else:

- the question or the task, in one line;
- what it saves for your company: rules, decisions and open customer files;
- if you agreed to it, who does what (name, work address, job title, manager, absence dates, never the reason) and the software the company pays for (plan, seats, dates and prices, never a balance or another payment).

Firmlore does not read your mailbox, your channels or your documents, and does not store the messages Claude read through your other connectors. Data is hosted in the European Union, never sold and never used to train models. See the [privacy page](https://firmlore.tech/privacy) and the [data processing agreement](https://firmlore.tech/dpa).

## What its tools can do in your name

Claude calls these tools for you, on your company's memory only. Nothing they do is public.

| What | Tools | What happens |
| --- | --- | --- |
| Send an email | `invite_people` | An invitation goes to the colleagues you name. Claude shows the list and waits for your yes. |
| Send an email | `hand_over`, `remove_member` | The colleague who takes over is written to. Claude first shows what will move, and waits for your yes. |
| Send an email | `save_colleagues` | Each person added to the organization chart gets one email with a link to be taken out. Only once the company and you have said yes (see below). |
| Change access | `set_member`, `remove_member` | Confirm a person, change their department, level or last day, or remove their access. Superadmins only, after your yes. A wider access is given on Firmlore's own page, never by Claude. |
| Change access | `link_domain` | Open the memory to another email domain of your group. Superadmins only, once a DNS record proves the domain. |
| Change access | `hand_over` | Give the files and rules of a colleague to another one. Administrators only, after your yes. |
| Save or change | `record_decision`, `learn_rule`, `suggest_correction`, `decide_proposal`, `record_check`, `save_open_file`, `save_software`, `build_role_bible` | Add, correct, approve or retire what the memory holds. An old rule stops guiding people and stays readable in the history. |
| Save or change | `mark_learned`, `whats_new`, `show_my_name`, `reading_progress`, `update_log` | Keep your own progress and choices. |
| Export | `export_bible` | A private link, valid 15 minutes, to the rules you are allowed to see, to save as a PDF. |
| Delete | none | No tool deletes a rule or a file. |
| Pay | none | `billing` shows your plan and a link to the payment page. You decide there. |

The other tools only read.

## What stays off until you turn it on

These parts are newer than version 1.0.2. Without a yes, nothing changes: a rule learned from a message stays with you until you release it, and then the head of the department approves it.

| Part | What goes where | It starts when |
| --- | --- | --- |
| Saving as it reads | The work rules, colleagues, software and customer files Claude finds in the apps you connected go to Firmlore, your company's memory | you answer yes to the question Claude asks before the first update. Otherwise Claude shows the list and you choose, as in version 1.0.2 |
| Sharing by itself | Rules found in your apps go to the colleagues they concern after three days, with a vague source: the app, the month and the job titles | a superadmin has said yes for the company, and you have said yes for your own apps |
| Who does what | Colleagues' names, work addresses, jobs, managers and absence dates go to your company's organization chart | both have said yes, or you agree to the exact list in the conversation |
| Software paid for | Product, plan and features go to a list everyone in the company sees. Prices are shown to administrators and finance only | both have said yes, or you agree to it in the conversation |
| Emails by itself | One to a person added to the chart, one to the colleague who can take over when someone is away or leaves, with an administrator in copy | both have said yes. Otherwise an administrator confirms each one |
| Daily update | Claude reads the work apps you connected, with your own access, and saves what is listed above | you press Schedule in Claude |

The question about saving is asked by Claude, in the conversation. The two questions about sharing are asked on Firmlore's own pages: one to the superadmin who creates the company, one to you when you connect Claude. They name what goes where, nothing is ticked in advance, and no answer counts as no. Claude cannot answer them for you. You can change your answer at any time in the [settings](https://firmlore.tech/app/settings).

Nothing in this plugin runs by itself. It has no hook and no script, and it downloads nothing. Claude follows the two files in `skills/firmlore`, which change only with a new version of the plugin. What Firmlore's server returns is information about your company: rules, files, dates and lists.

## Who sees what

People see the rules of their department, up to their level. You can keep or remove a rule you saved, and confidential matters are never shared by themselves. Colleagues are told the first time their access opens, and asked whether to show their name. No answer means anonymous.

The superadmins of your company can open everything saved in its memory, whatever you answered. This was already so in version 1.0.2, whose page did not say it. They also see a security log of sign-ins and access changes, never the questions asked.

## Business contacts

An open customer file can name one contact: name, job title and work address. They come from the conversations of the employee who saves the file, never from a bought list or a public directory. The company using Firmlore holds them on the basis of its legitimate interest (GDPR, article 6.1.f), to keep serving that customer when a colleague is away. Anyone listed can ask to be removed at support@firmlore.tech, and we act within one month.

## Help

Documentation: [firmlore.tech/docs](https://firmlore.tech/docs). Contact: support@firmlore.tech. Made by SASU EBO, Toulouse, France.
