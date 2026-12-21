# Raw notes (as taken), tagged by talk

## Keynote: The Agentic Web — Liad Yosef
ora.ai
mcp apps
uax + ax, agent first
world.ax

## Who's On-Call at 2 A.M.? — Shira Navot (best guess)
ai pipeline:
- gather evidence, cheapest
- judge 1, cheap, looks at everything
- judge 2, expensive, looks at low confidence judgments
- alert on findings
- human review, gives feedback to improve the loop
- store every finding and verdict
- record diagreements between 2 and 1 to investigate and improve
- keep determinism with code where possible

## Why Our Agents Got Worse — Or Rozenzweig
!!! eliminate toshba !!!
(תושב"ע = תורה שבעל פה, "oral Torah": tribal knowledge passed by word of mouth. Decisions that live only in people's heads; agents can't read them, so write them down as design logs.)

background
problem
qna
design
tradeoffs

## Build Whatever the Hell You Want — Ido Salomon
the problem: all agents think the same (the bell effect)
the solution: think for yourself what you want
healthy collabortion:
- ask the agent for more options
- ask the agent to challenge you

think if this is what you intended
in a world you could build anything, what would you choose to build

## The AI Control Plane — Oren Melamed
would you leave it running over night?
aggregate evals, wht does the factory verify?
manage agent dependecies with APM and distribute versioned packages
execution bill of materials

## Real-World Prompt Engineering — Nir Kaufman
nir talked about how he uses langchain to monitor prompts performance and a/b test prompts variations separately from the packaged code, nothing more to say on that.

## Panel: AI Transformation in R&D
ai writes all the code, let it go
focus on the judgement infrastructure
its challenging to manage all the automations and tools that each employee creates since its so easy
high risk orgs like appcharge invest a ton in agents observability and deterministic escalation evals for human review
its still an open question how do you solve the human code review which destroys the flywheel advantage vs LGTM which allows to go fast but doing things wrong i.e. recursive degredation
autonomous review needs to be iteratively improved with feedbackMRs can be approved without review but are automatically posted in the org chat to make it transparent and enable the opportunity for stakeholders to react if the dispprove or have comments
how do you prevent the next outage or incident when agents can reach production autonomously? lots of devops work to create the environment to be able to monitor the changes the agents push and deterministically set the red lines that agents cannot cross without a human.
every org needs to make a conceptual shift on the role of the developers from developing the product to developing the system that develops the product.
nobody works the same way they did a year ago, you can go much faster than before, the challenge is building the guardrails that steer us in the right direction.
the org leadership is incentivised to focus on tactical short term wins, but that is not how long term visions are realised, set the vision and prioritize the tasks that realize it.
orgs need to come to terms with the reality that the markets are constantly shifting and more likely than not will continue to be volatile for the next 5 or 10 years.
stop thinking small, you have tools that can do much more than you are used to, adjust your expactations to the other extreme, make delusional demands.
the big companies are automating away entire teams, people in silicon valley are afraid for their jobs.
the traditional roles are fading away and being replaced by generalist builders, the people that can make anything happen.
the traditional process is changing, when anyone can build anything, you can get feedback much faster to verify your understanding against the customers.
taste is the true value that humans bring to the table.
a design system is essential to manage the brand look and feel and it needs to be enforced deterministically.
beautiful code is less important to the business than getting the right thing to the client.
rework is two thirds of tokens, that is an engineering issue.
recruiting changed but builders are still required to know to code, that may not be true in a year if the person can build very well. the recruiting process is much more focused on building and may still deep dive into the code but the focus is shifting to delivering.
AI is a power tool and it takes time to adapt to it and learn to use it well.
take time to stay connected to developments in the field, its a real competitive advantage to understand the AI landscape.
focus more on the process than on the building itself.

## Taming the AI Coding Bill — Yarin Ronel
platform team lead
set two goals, use more tokens, spend less
started with cursor, a third of spend wan on the cursor fee of 0.25 usd per 1mil output tokens
moved off cursor to claude team plan and aws bedrock with a minimal spend obligation, with an internal tool to move sessions between them when reaching spend cap on claude plan
newer claude model spent 40% less tokens, so the ability to cahnge models is a strategic capability, be careful of long term obligations, own the layer between providers and your employees, use open standards to retain flexibility
cache write are disproportionately more expensive than cache reads, cahnge configuration to utilize cache more.
change defaults, compact on 400k tokens, use medium reasoning, use on demand tool loading. most people dont change the defaults so the org that does has an oportunity to change how most people work in the org.
less effective: headromm, RTK, Caveman. measure cost per task, benchmark with tools and without.

## Code, Don't Admin — Dina Matveev
sprints in jira are a mess, most tickets are urgent and behind and missing details.
a custom google app run application categorizes tickets by status and sends a slack message to every team member to read in the morning to stay on top of their tasks.
a scrum master agent tracks the sprint progress and raises a flag if the sprint is in risk, or tickets can be improved.
tickets can be created with claude consistently with a skill.
ticket estimation is a journey that requires code diving, considering new infra or refactoring, status of other tasks, and a million other things, but all of that can be recorded in the ticket skill. and yet, estimation is also dependent on the assignee, and that can be accounted for with historic data.
work with data, not gut feeling.
tooling is better than rules.
create ticket with skill -> scrum master agent runs in background to flag problems -> summary every morning helps stay on track -> continously improve the tooling

## PRs by Non-Devs — Raziel Amir
raziel is talking about how he made their non-technical team become ai-native. they added a shared org memory, deterministic evals, and human review on suggestions. the system cannot be a black box, if no one can explain a decision that decision is out of our control. org politics needs its own time. the winner turns people who are afraid into people who build. WSC builds the tools it used to buy, adapting the underlying idea behind them to their own method.
