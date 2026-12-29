# English Grammar Cheatsheet

Quick-reference rules and examples for everyday speaking and workplace communication.
Examples come from software work (standups, bugs, deployments, meetings) wherever possible.

**Legend:** ✅ correct · ❌ common mistake · 🔥 priority

---

## Table of contents

**A. Must learn (80%)**
1. [Sentence structure and formation](#1-sentence-structure-and-formation) 🔥
2. [Tenses](#2-tenses) 🔥
3. [Auxiliary verbs](#3-auxiliary-verbs) 🔥
4. [Subject-verb agreement](#4-subject-verb-agreement) 🔥
5. [Articles (a, an, the)](#5-articles-a-an-the)
6. [Prepositions](#6-prepositions)
7. [Modal verbs](#7-modal-verbs)
8. [Question formation](#8-question-formation) 🔥
9. [Pronouns and determiners](#9-pronouns-and-determiners)
10. [Conjunctions and connectors](#10-conjunctions-and-connectors)
11. [Gerunds and infinitives](#11-gerunds-and-infinitives)
12. [Conditionals](#12-conditionals)
13. [Active and passive voice](#13-active-and-passive-voice)
14. [Relative clauses](#14-relative-clauses)
15. [Direct and indirect speech](#15-direct-and-indirect-speech)

**B. Learn gradually (15%)**
16. [Collocations](#16-collocations)
17. [Phrasal verbs](#17-phrasal-verbs)
18. [Formal and informal expressions](#18-formal-and-informal-expressions)
19. [Other B-list topics](#19-other-b-list-topics-quick-reference)

**Plan**
- [Leave for later (5%)](#c-leave-for-later-5-or-less)
- [Common mistakes by Hindi speakers](#common-mistakes-by-hindi-speakers)
- [Daily schedule](#daily-english-schedule) · [Six-month roadmap](#six-month-roadmap) · [Work practice](#connect-english-with-your-software-job) · [Using Raymond Murphy](#how-to-use-raymond-murphy)

---

# A. Must learn — 80% of your grammar effort

## 1. Sentence structure and formation

**Basic word order: Subject + Verb + Object (SVO).** Hindi is SOV, so this is the #1 thing to fix.

| Pattern | Example |
| --- | --- |
| S + V | The server crashed. |
| S + V + O | I fixed the bug. |
| S + V + Complement | The build is green. |
| S + V + O + O | I sent the client an update. |
| S + V + O + Complement | They made me the team lead. |
| S + V + Adverbial | The meeting starts at 10. |

**Full order of a sentence:**

```
Subject + Verb + Object + Manner + Place + Time
I       + fixed + the bug + quickly + in production + yesterday.
```

**Four sentence types**

| Type | Example |
| --- | --- |
| Statement | The API is slow. |
| Negative | The API isn't slow. |
| Question | Is the API slow? |
| Command | Restart the API. |

**Rules**
- Every sentence needs a subject and a verb. ❌ *Is raining.* ✅ *It is raining.*
- Use dummy subjects **it / there**: *It's late. There is a bug in the login flow.*
- Adjective comes **before** the noun: *a critical bug*, not *a bug critical*.
- Adverbs of frequency go **before the main verb** but **after "be"**: *I usually deploy on Fridays. / I am usually online by 9.*

---

## 2. Tenses

### The 12 tenses at a glance

| | Simple | Continuous | Perfect | Perfect continuous |
| --- | --- | --- | --- | --- |
| **Present** | I **work** | I **am working** | I **have worked** | I **have been working** |
| **Past** | I **worked** | I **was working** | I **had worked** | I **had been working** |
| **Future** | I **will work** | I **will be working** | I **will have worked** | I **will have been working** |

### When to use each (the ones you need daily are marked 🔥)

| Tense | Use for | Example |
| --- | --- | --- |
| Present simple 🔥 | Habits, facts, schedules | I **attend** standup every day. The build **runs** at 2 AM. |
| Present continuous 🔥 | Happening now / temporary / planned future | I **am working** on the payment module. I'**m meeting** the client tomorrow. |
| Present perfect 🔥 | Past action with present result; experience; unfinished time | I'**ve fixed** the bug. I'**ve worked** here for two years. |
| Present perfect continuous | Ongoing activity from past till now (focus on duration) | I'**ve been debugging** this since morning. |
| Past simple 🔥 | Finished action at a finished time | I **deployed** the fix yesterday. |
| Past continuous | Action in progress in the past, often interrupted | I **was testing** when the server **went** down. |
| Past perfect | Earlier past before another past | The client **had reported** the issue before we **noticed** it. |
| Past perfect continuous | Duration up to a past point | We **had been waiting** for an hour when the build finished. |
| Future simple (will) 🔥 | Decisions now, promises, predictions | I'**ll check** and get back to you. |
| Going to 🔥 | Plans already decided; evidence-based predictions | I'**m going to** refactor this next sprint. |
| Future continuous | In progress at a future time | I'**ll be working** on it at 5 PM. |
| Future perfect | Completed before a future time | I'**ll have finished** the feature by Friday. |

### Key decision: Past simple vs present perfect

| Past simple | Present perfect |
| --- | --- |
| Finished time is stated or understood | No specific time / time not finished |
| I **finished** it **yesterday**. | I'**ve** already **finished** it. |
| ❌ I have finished it yesterday. | ✅ I have finished it **today / this week**. |

**Time-word signals**

| Tense | Signal words |
| --- | --- |
| Present simple | always, usually, every day, often, never |
| Present continuous | now, currently, at the moment, this week |
| Present perfect | already, yet, just, ever, never, since, for, so far |
| Past simple | yesterday, last week, ago, in 2023 |
| Future | tomorrow, next week, soon, by Friday |

**since vs for:** *since* + point in time (*since Monday, since 2022*) · *for* + duration (*for three days, for two years*).

**Stative verbs** are not used in continuous form: *know, understand, believe, like, want, need, own, seem, prefer*.
❌ *I am knowing the answer.* ✅ *I know the answer.*
❌ *I am having two years of experience.* ✅ *I have two years of experience.*

---

## 3. Auxiliary verbs

Helping verbs that build tenses, questions, negatives and passives.

| Auxiliary | Forms | Used for | Example |
| --- | --- | --- | --- |
| **be** | am, is, are, was, were, been, being | Continuous tenses, passive | She **is** coding. It **was** tested. |
| **do** | do, does, did | Questions & negatives in simple tenses, emphasis | **Do** you use Git? I **didn't** push it. I **do** understand. |
| **have** | have, has, had | Perfect tenses | We **have** released v2. |
| **Modals** | can, will, should, must… | Ability, possibility, advice | See [Modal verbs](#7-modal-verbs) |

**Rules**
- After **do/does/did**, use the **base verb**: ❌ *Did you sent it?* ✅ *Did you send it?*
- **does** only with he/she/it: *Does she know? / Do they know?*
- Negative = auxiliary + **not**: *is not (isn't), do not (don't), has not (hasn't), will not (won't)*.
- Short answers repeat the auxiliary: *Have you tested it? — Yes, I **have**. / No, I **haven't**.*

---

## 4. Subject-verb agreement

**Core rule:** singular subject → singular verb; plural subject → plural verb. In present simple, he/she/it takes **-s**.

| Subject | Verb | Example |
| --- | --- | --- |
| He / she / it / one person / one thing | **-s / is / has / does / was** | The test **fails**. She **has** a meeting. |
| I / you / we / they / plural | **base / are / have / do / were** | The tests **fail**. They **have** a meeting. |

**Tricky cases**

| Rule | ✅ Example |
| --- | --- |
| Ignore words between subject and verb | The list **of bugs is** long. |
| *Each, every, everyone, nobody, someone* → singular | Every developer **has** access. |
| *Either/neither … or/nor* → verb agrees with the nearer subject | Neither the manager nor **the developers were** informed. |
| *A number of* → plural; *the number of* → singular | A number of users **are** affected. The number of users **is** growing. |
| Uncountable nouns → singular | The information **is** correct. The data **is** ready. (*data are* is formal/academic) |
| Team / company / management → usually singular | The team **is** working on it. |
| *There is* + singular, *there are* + plural | There **are** two issues. There **is** one issue. |
| Amounts of time/money → singular | Two hours **is** enough. |
| *One of the + plural noun* → singular verb | One of the servers **is** down. |
| *Everybody / nobody* | Nobody **knows** the root cause yet. |

---

## 5. Articles (a, an, the)

| Article | Use | Example |
| --- | --- | --- |
| **a** | First mention, one of many, before a consonant **sound** | **a** bug, **a** user (/juː/), **a** university |
| **an** | Same, before a vowel **sound** | **an** API, **an** hour, **an** MR, **an** issue |
| **the** | Specific / already mentioned / only one / both people know which | I found a bug. **The** bug is in **the** login page. |
| **no article** | General plural / uncountable, names, most languages, meals, *at work, at home* | **Developers** like coffee. I use **Java**. I'm **at work**. |

**Use "the" with**
- Unique things: *the internet, the cloud, the CEO, the sun*
- Superlatives and ordinals: *the best option, the first step, the same issue*
- Rivers, oceans, plural countries: *the Ganges, the USA, the UK, the Netherlands*
- Things defined by the sentence: *the code that you wrote*

**No article with**
- Names of people, companies, most countries and cities: *Google, India, Pune*
- General statements with plural/uncountable: *Testing is important.*
- Languages and subjects: *She speaks English. I study mathematics.*

❌ *I am software engineer.* ✅ *I am **a** software engineer.*
❌ *Please share the feedback about your experience in general.* ✅ *Please share **feedback**.* (general)

---

## 6. Prepositions

### Time: at / on / in

| Preposition | Use | Example |
| --- | --- | --- |
| **at** | Exact time, *night, the weekend (UK)* | at 10 AM, at noon, at night |
| **on** | Days and dates | on Monday, on 5 March, on my birthday |
| **in** | Months, years, seasons, parts of day, future duration | in June, in 2025, in the morning, in two days |

Other time words: **by** Friday (deadline, no later than) · **until** Friday (continues up to) · **during** the meeting · **for** two hours · **since** Monday · **within** 24 hours.

### Place: at / on / in

| Preposition | Use | Example |
| --- | --- | --- |
| **at** | A point / location | at the office, at the desk, at the door |
| **on** | Surface, floor, line, platform | on the screen, on the 3rd floor, on GitHub, on Slack |
| **in** | Inside / enclosed space / area | in the room, in the code, in India, in the file |

### Common verb + preposition combinations

| ✅ Say | ❌ Not |
| --- | --- |
| depend **on** | depend of |
| work **on** a feature | work at a feature |
| work **for** a company / **at** a company | work in a company (acceptable, but less natural) |
| interested **in** | interested for |
| good **at** | good in |
| responsible **for** | responsible of |
| reply **to** an email | reply an email |
| listen **to** | listen |
| wait **for** | wait |
| apply **for** a job | apply to a job (for = the position) |
| aware **of** | aware about |
| **discuss** something | discuss about something |
| **explain** it **to** me | explain me |
| **contact** him | contact to him |
| **attend** a meeting | attend to a meeting |

---

## 7. Modal verbs

**Form:** modal + **base verb** (no *to*, no *-s*). ❌ *He can codes.* ❌ *He must to go.* ✅ *He can code.*

| Modal | Meaning | Example |
| --- | --- | --- |
| **can** | Ability, permission, possibility | I **can** fix it. **Can** I share my screen? |
| **could** | Past ability, polite request, possibility | **Could** you review my PR? It **could** be a cache issue. |
| **may** | Formal permission, possibility | **May** I ask a question? It **may** take longer. |
| **might** | Weaker possibility | The release **might** slip. |
| **will** | Future, promise, willingness | I **will** send the report. |
| **would** | Polite requests, hypothetical, offers | **Would** you like to join? I **would** prefer option B. |
| **shall** | Suggestions/offers (formal, with I/we) | **Shall** we start? |
| **should** | Advice, expectation | You **should** add tests. It **should** work now. |
| **must** | Strong obligation, certainty | We **must** fix this before release. He **must** be busy. |
| **have to** | External obligation | I **have to** submit the report by 5. |
| **don't have to** | No obligation (optional) | You **don't have to** join. |
| **mustn't** | Prohibition | You **mustn't** push directly to main. |
| **need to** | Necessity | We **need to** update the dependencies. |

**Past/perfect modals (modal + have + V3)**
- *should have* → regret: *I **should have** tested it.*
- *could have* → missed possibility: *We **could have** caught it earlier.*
- *must have* → strong guess about past: *Someone **must have** changed the config.*
- *might have* → weak guess: *The job **might have** failed overnight.*

**Politeness ladder (requests):** *Can you…? → Could you…? → Would you…? → Would you mind + -ing…?*

---

## 8. Question formation

### Yes/No questions — invert subject and auxiliary

| Statement | Question |
| --- | --- |
| You **are** ready. | **Are** you ready? |
| She **has** tested it. | **Has** she tested it? |
| They **can** join. | **Can** they join? |
| You **work** remotely. (no auxiliary) | **Do** you work remotely? |
| He **fixed** it. | **Did** he fix it? |

### Wh- questions

```
Wh-word + auxiliary + subject + main verb + rest?
What    + are       + you     + working on?
Why     + did       + the build + fail?
How long + have     + you     + been working here?
```

| Wh-word | Asks about | Example |
| --- | --- | --- |
| What | Thing / action | What is the issue? |
| Which | Choice | Which branch should I use? |
| Who | Person | Who is handling the release? |
| Whose | Owner | Whose task is this? |
| Where | Place | Where are the logs stored? |
| When | Time | When is the deadline? |
| Why | Reason | Why is the test failing? |
| How | Method / condition | How did you fix it? |
| How much / many | Amount (uncountable / countable) | How much time do we have? How many users are affected? |
| How long / often | Duration / frequency | How often do we deploy? |

### Subject questions — no do/does/did

When *who/what* is the **subject**, keep normal order:
✅ *Who **broke** the build?* ❌ *Who did break the build?*
✅ *What **happened**?* ❌ *What did happen?*

### Indirect (polite) questions — normal word order, no do/does/did

| Direct | Indirect |
| --- | --- |
| Where **is** the doc? | Could you tell me where the doc **is**? |
| When **does** the meeting start? | Do you know when the meeting **starts**? |
| **Did** he approve it? | Do you know **if/whether** he approved it? |

❌ *Can you tell me where is the doc?*

### Question tags (quick)
Positive statement → negative tag; negative statement → positive tag.
*It's working, **isn't it**? You haven't deployed yet, **have you**? Let's start, **shall we**?*

---

## 9. Pronouns and determiners

### Pronouns

| Subject | Object | Possessive adj. | Possessive pronoun | Reflexive |
| --- | --- | --- | --- | --- |
| I | me | my | mine | myself |
| you | you | your | yours | yourself / yourselves |
| he | him | his | his | himself |
| she | her | her | hers | herself |
| it | it | its | — | itself |
| we | us | our | ours | ourselves |
| they | them | their | theirs | themselves |

- **its** (possessive) vs **it's** (it is): *The service restarted on **its** own. **It's** down again.*
- **Me** after prepositions: *between you and **me***, *send it to John and **me***.
- **Myself** only for reflexive/emphasis: ❌ *Myself Aman.* ✅ *I'm Aman. / This is Aman.*
- Use **they/them** for one person when gender is unknown: *Ask the reviewer if **they** are free.*

### Determiners

| Determiner | With | Example |
| --- | --- | --- |
| this / these | Near, singular / plural | **this** file, **these** files |
| that / those | Far, singular / plural | **that** issue, **those** issues |
| much | Uncountable (questions/negatives) | not **much** time |
| many | Countable plural | **many** bugs |
| a lot of / lots of | Both | **a lot of** work, **a lot of** tickets |
| little / a little | Uncountable (not enough / some) | **a little** time left |
| few / a few | Countable (not enough / some) | **a few** comments |
| some | Positive statements, offers | I have **some** questions. |
| any | Negatives and questions | Do you have **any** questions? |
| each / every | Singular noun | **every** sprint, **each** member |
| all / both | Plural | **all** tests, **both** options |
| either / neither | One of two / none of two | **either** day works; **neither** option works |
| less / fewer | Uncountable / countable | **less** memory, **fewer** errors |

---

## 10. Conjunctions and connectors

| Purpose | Words | Example |
| --- | --- | --- |
| Add | and, also, as well as, in addition, moreover, furthermore | I fixed the bug. **In addition**, I added tests. |
| Contrast | but, however, although, though, even though, whereas, on the other hand | **Although** the fix works, it's slow. |
| Reason | because, since, as, due to + noun, because of + noun | The release is delayed **due to** a bug. |
| Result | so, therefore, as a result, that's why | Tests failed, **so** I reverted it. |
| Condition | if, unless, as long as, provided that | It works **as long as** the cache is warm. |
| Time | when, while, before, after, as soon as, until | I'll merge it **as soon as** CI passes. |
| Purpose | to, so that, in order to | I added logs **so that** we can trace the issue. |
| Example | for example, for instance, such as, like | Use a queue, **for example** Kafka. |
| Sequence | first, then, next, after that, finally | **First** I reproduced it, **then** I fixed it. |
| Summarize | in short, overall, to sum up | **Overall**, the sprint went well. |

**Rules**
- **because** + clause; **because of / due to** + noun: *because it failed* / *because of the failure*.
- **although** + clause; **despite / in spite of** + noun or -ing: *although it was late* / *despite the delay*.
- **However** starts a new sentence or follows a semicolon, with a comma: *It works; **however**, it's slow.*
- Don't double up: ❌ *Although it works, but it is slow.* ✅ *Although it works, it is slow.*

---

## 11. Gerunds and infinitives

**Gerund** = verb + **-ing** used as a noun. **Infinitive** = **to** + base verb.

| Use | Gerund (-ing) | Infinitive (to + verb) |
| --- | --- | --- |
| As subject | **Testing** is important. | (rare) *To test is important.* |
| After prepositions | interested **in learning**, good **at debugging**, **before deploying** | ❌ never |
| To show purpose | — | I called **to ask** about the issue. |
| After adjectives | — | It's easy **to use**. I'm happy **to help**. |

### Verbs followed by -ing
enjoy, avoid, finish, suggest, recommend, consider, mind, keep, practise, deny, risk, delay, miss, can't help, look forward to, be used to

*I suggest **using** Redis. I **look forward to hearing** from you. Would you mind **sharing** your screen?*

### Verbs followed by to + verb
want, need, plan, decide, hope, expect, agree, refuse, promise, manage, afford, offer, learn, seem, tend, would like

*I **plan to migrate** next week. We **decided to roll back**.*

### Verbs with both (meaning changes)

| Verb | + -ing | + to + verb |
| --- | --- | --- |
| stop | stop the activity: *I stopped **using** Eclipse.* | stop in order to: *I stopped **to take** a call.* |
| remember | memory of past: *I remember **sending** it.* | don't forget (future): *Remember **to send** it.* |
| forget | past memory: *I'll never forget **meeting** him.* | fail to do: *I forgot **to push** the code.* |
| try | experiment: *Try **clearing** the cache.* | make an effort: *I tried **to fix** it, but couldn't.* |

Same meaning with both: *like, love, hate, start, begin, continue, prefer*.

⚠️ *look forward **to**, be used **to**, object **to**, when it comes **to*** — here *to* is a preposition, so use **-ing**.
❌ *I look forward to hear from you.* ✅ *I look forward to **hearing** from you.*

---

## 12. Conditionals

| Type | Use | If-clause | Main clause | Example |
| --- | --- | --- | --- | --- |
| **Zero** | Facts, always true | present simple | present simple | If the cache **expires**, the app **fetches** fresh data. |
| **First** | Real/likely future | present simple | **will** + verb | If CI **passes**, I'**ll merge** it. |
| **Second** | Unreal/unlikely present or future | past simple | **would** + verb | If I **had** more time, I **would refactor** this. |
| **Third** | Unreal past (regret) | past perfect | **would have** + V3 | If we **had tested** it, we **would have caught** the bug. |
| **Mixed** | Past condition → present result | past perfect | would + verb | If I **had joined** earlier, I **would know** the codebase better now. |

**Rules**
- **Never use *will* in the if-clause.** ❌ *If it will fail, …* ✅ *If it fails, …*
- Second conditional uses **were** for all persons (formal): *If I **were** you, I'd ask the lead.*
- **unless** = if not: *Don't merge **unless** it's approved.*
- Other condition words: *as long as, provided that, in case, otherwise*.
- Order can flip; use a comma only when *if* comes first: *If it fails, call me. / Call me if it fails.*

---

## 13. Active and passive voice

**Passive form: object + be (in the right tense) + past participle (V3) + (by + agent)**

| Tense | Active | Passive |
| --- | --- | --- |
| Present simple | They **review** the code. | The code **is reviewed**. |
| Present continuous | They **are reviewing** the code. | The code **is being reviewed**. |
| Present perfect | They **have reviewed** the code. | The code **has been reviewed**. |
| Past simple | They **reviewed** the code. | The code **was reviewed**. |
| Past continuous | They **were reviewing** the code. | The code **was being reviewed**. |
| Past perfect | They **had reviewed** the code. | The code **had been reviewed**. |
| Future (will) | They **will review** the code. | The code **will be reviewed**. |
| Modal | They **should review** the code. | The code **should be reviewed**. |

**When to use passive**
- The doer is unknown or unimportant: *The database **was migrated** last night.*
- The action/result matters more: *The issue **has been fixed**.*
- To sound neutral/polite (avoid blame): *A mistake **was made** in the config.* vs *You made a mistake.*

**When to prefer active:** most everyday speech — it is shorter and clearer. *I deployed the fix* beats *The fix was deployed by me.*

Only verbs with an object can be passive. ❌ *The server was crashed.* ✅ *The server crashed.*

---

## 14. Relative clauses

Add information about a noun.

| Pronoun | Refers to | Example |
| --- | --- | --- |
| **who** | People | The developer **who** wrote this has left. |
| **which** | Things | The service **which** handles payments is down. |
| **that** | People or things (defining only) | The bug **that** you reported is fixed. |
| **whose** | Possession | The user **whose** account was locked has called. |
| **where** | Place | This is the file **where** the error occurs. |
| **when** | Time | Friday is the day **when** we release. |
| **whom** | People as object (formal) | The person **whom** I contacted replied. |

### Defining vs non-defining

| Defining (essential info) | Non-defining (extra info) |
| --- | --- |
| No commas | **Commas** |
| *that* allowed | **No *that*** |
| The laptop **that I use** is slow. (which laptop?) | My laptop, **which is five years old**, is slow. (extra detail) |

**Dropping the pronoun:** in defining clauses, you can drop *who/which/that* when it is the **object**:
*The PR (that) I raised was approved.* — but not when it's the subject: *The PR **that** fixes the bug was approved.*

❌ *The tool which I use it is free.* (no extra pronoun) ✅ *The tool which I use is free.*

---

## 15. Direct and indirect speech

**Rule:** when the reporting verb is past (*said, told, asked*), move the tense one step back.

| Direct | Indirect |
| --- | --- |
| present simple: "I **work** remotely." | past simple: He said he **worked** remotely. |
| present continuous: "I **am fixing** it." | past continuous: He said he **was fixing** it. |
| present perfect: "I **have finished**." | past perfect: He said he **had finished**. |
| past simple: "I **sent** it." | past perfect: He said he **had sent** it. |
| will: "I **will** call." | would: He said he **would** call. |
| can: "I **can** help." | could: He said he **could** help. |
| must: "You **must** attend." | had to: He said I **had to** attend. |

**Other changes**

| Direct | Indirect |
| --- | --- |
| now | then |
| today | that day |
| yesterday | the day before / the previous day |
| tomorrow | the next day / the following day |
| here | there |
| this / these | that / those |
| ago | before |

**say vs tell:** *say* (something) — *He **said** (that) he was busy.* · *tell* + person — *He **told me** (that) he was busy.* ❌ *He said me.*

**Reported questions** use statement order and *if/whether* for yes/no:
"Are you free?" → She **asked if I was** free.
"Where is the doc?" → He **asked where the doc was**.

**Reported commands** use *to / not to*: "Don't push to main." → She **told us not to push** to main.

**No backshift needed** if the fact is still true or the reporting verb is present: *He says he **is** busy. She said the API **uses** OAuth.*

---

# B. Learn gradually — 15% of your grammar effort

## 16. Collocations

Words that naturally go together. Learn them as chunks.

| Verb | Natural partners |
| --- | --- |
| **make** | a decision, a mistake, progress, a change, a plan, an effort, sense |
| **do** | work, research, a task, a favour, your best, business, a review |
| **take** | a break, a look, time, responsibility, notes, ownership, action |
| **have** | a meeting, a call, a discussion, an idea, a look |
| **give** | feedback, an update, a demo, a presentation, an estimate |
| **raise** | a PR, a ticket, a concern, an issue, a question |
| **meet** | a deadline, requirements, expectations |
| **run** | tests, a script, a query, a meeting |
| **fix / resolve** | a bug, an issue, a conflict |

Other useful chunks: *strong coffee, heavy traffic, tight deadline, high priority, root cause, quick question, rough estimate, critical issue, at the end of the day, in the long run*.

❌ *do a mistake* ✅ *make a mistake* · ❌ *make a task* ✅ *do a task* · ❌ *take a decision* (Indian English) ✅ *make a decision*

---

## 17. Phrasal verbs

Verb + particle with a new meaning. Learn the most common workplace ones first.

| Phrasal verb | Meaning | Example |
| --- | --- | --- |
| set up | configure / arrange | Can you **set up** the environment? |
| look into | investigate | I'll **look into** the issue. |
| figure out | understand / solve | I **figured out** the root cause. |
| come up with | think of (an idea) | We **came up with** a workaround. |
| follow up (on) | check again later | I'll **follow up on** this tomorrow. |
| reach out (to) | contact | Feel free to **reach out**. |
| get back to | reply later | I'll **get back to** you by EOD. |
| carry out | perform | We **carried out** load testing. |
| roll back | revert | We **rolled back** the release. |
| roll out | release gradually | We're **rolling out** the feature next week. |
| bring up | mention a topic | I'll **bring** it **up** in the meeting. |
| point out | draw attention to | She **pointed out** a bug in my PR. |
| go through | review in detail | Let's **go through** the design. |
| put off | postpone | We **put off** the release. |
| call off | cancel | The meeting was **called off**. |
| run into | encounter (a problem) | I **ran into** a dependency issue. |
| break down | stop working / split into parts | The server **broke down**. Let's **break** the task **down**. |
| catch up (on) | get up to date | Let's **catch up** after lunch. |
| sort out | resolve | I'll **sort out** the access issue. |
| hand over | transfer responsibility | I'll **hand over** the module before my leave. |
| fill in (for) | substitute | Can you **fill in for** me at standup? |
| work out | find a solution / succeed | It didn't **work out**. |
| hold on | wait | **Hold on**, let me check. |
| log in / log out | enter / exit a system | I can't **log in**. |

**Separable** (object can go in the middle): *set it up, roll it back, bring it up* — with a **pronoun**, it must go in the middle: ❌ *set up it* ✅ *set it up*.

---

## 18. Formal and informal expressions

| Purpose | Informal (chat, teammates) | Formal (email, client, management) |
| --- | --- | --- |
| Greeting | Hi / Hey | Dear Mr. Sharma / Hello team |
| Asking | Can you…? | Could you please…? / Would you be able to…? |
| Wanting | I want… | I would like… |
| Sorry | Sorry! | I apologize for… / Apologies for the delay. |
| Thanks | Thanks! | Thank you for your support. / I appreciate your help. |
| Informing | Just so you know… | Please note that… / I would like to inform you that… |
| Attaching | Here's the file. | Please find attached… / I've attached… |
| Delay | It'll be late. | There will be a slight delay due to… |
| Problem | There's a problem. | We've identified an issue with… |
| Disagree | No, that's wrong. | I see your point, but… / I'm not sure I agree. |
| Asking to repeat | What? | Sorry, could you repeat that? |
| Checking understanding | Got it? | Does that make sense? / Please let me know if you have any questions. |
| Follow-up | Any update? | Just following up on my previous email. |
| Closing | Cheers / Thx | Best regards / Kind regards |
| Need | ASAP | at your earliest convenience |

**Polite disagreement phrases:** *I see your point, but… · That's a good idea; however… · Have we considered…? · I'm not entirely convinced that… · What if we tried…?*

**Avoid these Indian-English habits in formal writing:** *do the needful, kindly revert, prepone, PFA, same will be shared* → use *please take care of it, please reply, move earlier, please find attached, I'll share it*.

---

## 19. Other B-list topics (quick reference)

| Topic | Pattern | Example |
| --- | --- | --- |
| **Question tags** | positive → negative tag; negative → positive tag | It works, **doesn't it**? You're not busy, **are you**? |
| **Causative** | have/get + object + V3 (someone else does it) | I **had** my laptop **repaired**. We **got** the server **upgraded**. |
| | have + person + base verb / get + person + to + verb | I'll **have** QA **test** it. I **got** him **to review** it. |
| **Noun clauses** | that / what / whether / how + clause, used as a noun | **What you said** makes sense. I think **(that) it's fixed**. I don't know **whether it works**. |
| **Adverbial clauses** | when / because / although / if / so that + clause | **When the build finishes**, I'll test it. |
| **Participle clauses** | -ing (active) / V3 (passive) to shorten | **Having fixed** the bug, I closed the ticket. **Written** in Go, the tool is fast. |
| **Comparatives** | short adj + -er than / more + long adj than | faster **than**, **more** reliable **than**, **as** fast **as** |
| **Superlatives** | the + -est / the most | **the fastest**, **the most** reliable, **the best** |
| | Irregular | good → better → best · bad → worse → worst · far → further → furthest |
| **Reported questions** | asked + wh-word / if + statement order | She asked **what time the meeting started**. |
| **Common idioms** | — | *on the same page* (agree), *ballpark figure* (rough estimate), *touch base* (talk briefly), *the ball is in your court*, *hit the ground running*, *back to square one*, *a quick win*, *low-hanging fruit* |

---

# C. Leave for later — 5% or less

You don't need these for everyday professional communication. Learn them only after the A and B lists feel natural.

- Advanced inversion (*Never have I seen…, Hardly had we started when…*)
- Cleft sentences (*It was John who fixed it. What I need is more time.*)
- Complex subjunctive (*It is essential that he be present.*)
- Advanced ellipsis and substitution
- Rare literary grammar
- Obscure idioms
- Extremely sophisticated C2 structures

---

# Common mistakes by Hindi speakers

| ❌ Mistake | ✅ Correct | Why |
| --- | --- | --- |
| I am having two years experience. | I **have** two years **of** experience. | *have* (own) is stative |
| I am working here since 2022. | I **have been working** here since 2022. | Past → now = perfect continuous |
| Myself Aman. | I'm Aman. / This is Aman. | *myself* is reflexive only |
| Discuss about the issue. | **Discuss** the issue. | *discuss* takes no preposition |
| Explain me the flow. | Explain the flow **to me**. | explain something **to** someone |
| What you are doing? | What **are you** doing? | Invert in questions |
| Where you went yesterday? | Where **did you go** yesterday? | Use *did* + base verb |
| He don't know. | He **doesn't** know. | he/she/it → does |
| I didn't went. | I didn't **go**. | base verb after did |
| Today morning I deployed. | **This** morning I deployed. | *this morning / this evening* |
| I will tell you after some time. | I'll tell you **in a while / later**. | natural phrasing |
| Revert back to me. | **Reply to** me. / **Get back to** me. | *revert* = go back to a previous state |
| Do one thing… | Here's what you can do… | literal translation |
| Prepone the meeting. | **Move** the meeting **earlier**. / **Bring** it **forward**. | *prepone* isn't standard |
| Only I did it. | I did it **myself** / I **only** did that part. | *only* placement changes meaning |
| He is my cousin brother. | He is my **cousin**. | *cousin* covers both |
| Return back / repeat again | **Return** / **repeat** | redundant |
| I have completed it yesterday. | I **completed** it yesterday. | finished time → past simple |
| Can you tell me where is the doc? | Can you tell me where **the doc is**? | indirect question → statement order |
| He is coming tomorrow, isn't it? | He is coming tomorrow, **isn't he**? | tag matches subject + auxiliary |
| I have a doubt. | I have a **question**. | *doubt* = disbelief in standard English |
| Pass out from college | **Graduate** from college | *pass out* = faint |
| Very much useful | **Very useful** | adjective intensifier |
| Each and every developers | **Every developer** | every + singular |

---

# Daily English schedule

| Block | What to do |
| --- | --- |
| **Grammar** | Learn one concept, understand the rules, make your own examples. |
| **Speaking** | Speak about your day, work, experiences or opinions. Record yourself. |
| **Listening** | Listen to natural English conversations (podcasts, tech talks, series). |
| **Vocabulary and revision** | Learn five useful words and revise previous mistakes. |

---

# Six-month roadmap

| Month | Grammar focus | Speaking focus |
| --- | --- | --- |
| 1 | Sentence formation, tenses, auxiliaries | Daily conversations |
| 2 | Questions, articles, prepositions | Asking and answering questions |
| 3 | Modals, subject-verb agreement, connectors | Expressing opinions |
| 4 | Conditionals, passive, relative clauses | Explaining situations |
| 5 | Gerunds, infinitives, reported speech | Storytelling and discussions |
| 6 | Revision, common advanced structures | Interviews, meetings, presentations |

Pronunciation, listening and speaking continue throughout all six months.

---

# Connect English with your software job

Practise with real work situations instead of textbook examples.

| Situation | Prompt | Sample answer (grammar used) |
| --- | --- | --- |
| Daily standup | What did you work on yesterday? | **Yesterday I worked** on the login API. **Today I'm going to** write tests. **I'm blocked** on DB access. (past simple, going to, present continuous) |
| Bug fixing | Explain the root cause of a bug. | The issue **was caused** by a null value **that wasn't** handled. **If** the field **is** empty, the service **throws** an exception. (passive, relative clause, zero conditional) |
| Deployment | Give a deployment update. | The release **has been deployed** to staging. **Once** QA **signs** off, **we'll push** it to production. (present perfect passive, first conditional) |
| Meetings | Disagree politely. | **I see your point, but** I think we **should** consider the performance impact. (connector, modal) |
| Project discussion | Explain the architecture. | The frontend **sends** requests to an API gateway, **which routes** them to microservices. (present simple, non-defining relative clause) |
| Interviews | Explain your technical experience. | **I've been working** as a backend developer **for** three years. **I've built** REST APIs **using** Java and Spring Boot. (present perfect (continuous), gerund) |
| Client calls | Explain delays and solutions. | **Due to** an unexpected dependency issue, the feature **will be delayed** by two days. **To minimise** the impact, **we're going to** release the core part first. (connector, future passive, infinitive of purpose) |

---

# How to use Raymond Murphy

*English Grammar in Use* — use it as a reference, not a novel.

1. Pick a topic from this cheatsheet.
2. Find the matching unit in the book (use the index / contents).
3. Read the left-page explanation.
4. Solve the right-page exercises.
5. Ask AI to explain your mistakes in Hindi.
6. Write 5–10 original sentences — ideally about your own work.
7. Say those sentences aloud.

Keep short notes only for concepts you repeatedly forget — add them to the [common mistakes](#common-mistakes-by-hindi-speakers) table above.

### Murphy unit finder (Intermediate, 5th edition — approximate)

| Topic | Units |
| --- | --- |
| Present tenses | 1–4 |
| Past tenses | 5–6 |
| Present perfect | 7–14 |
| Past perfect | 15–16 |
| Future | 19–25 |
| Modals | 26–37 |
| Conditionals / wish | 38–40 |
| Passive | 42–45 |
| Reported speech | 47–48 |
| Questions and auxiliaries | 49–52 |
| Gerunds and infinitives | 53–68 |
| Articles and nouns | 69–80 |
| Pronouns and determiners | 81–91 |
| Relative clauses | 92–96 |
| Adjectives, adverbs, comparison | 97–112 |
| Conjunctions | 113–120 |
| Prepositions | 121–136 |
| Phrasal verbs | 137–145 |

*Unit numbers vary between editions — check your book's contents page.*
