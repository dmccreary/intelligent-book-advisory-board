---
title: 'Responsible Use of Intelligent Textbooks'
description: 'A plain-language guide to the questions schools and colleges should ask before adopting intelligent textbooks, organized around the five-level model: accuracy, copyright, open educational resources, student data and AI.'
image: img/cover.png
---

# Responsible Use of Intelligent Textbooks

!!! note "Draft for board review"
    Version 0.1, November 2026. This guide has not yet been approved by the
    Intelligent Book Advisory Board. Comments and corrections are welcome
    through the [GitHub repository](https://github.com/dmccreary/intelligent-book-advisory-board/issues).

## Who this guide is for

This guide is for people in schools, school districts, colleges and
universities who have been asked to decide whether to use intelligent
textbooks, or to write the policy that governs them. You might be a teacher or
faculty member on a curriculum committee, a department chair, a curriculum
director, a librarian, a dean or a school board member.

We wrote it with a particular reader in mind. That reader's first question is
simple: **is the material correct, and is it good enough for our students?**
They have heard that intelligent textbooks are often free, but they are not
sure what "free" means legally, and they worry about copyright. They have
heard the term *open educational resources* but have not had time to learn
what it means. And they may not yet know that some kinds of intelligent
textbooks can record what each student does and recommend what the student
should study next.

If that sounds like you, this guide walks you through each of those topics in
plain language and gives you a list of questions to ask before you adopt.

## How to use this guide

The guide is built around the **five-level model** of intelligent textbooks.
Each level adds new capabilities, and each new capability raises new
questions. The questions are **cumulative**: a Level 3 book raises all the
questions of Levels 1 and 2, plus some new ones.

| Level | Name | What it adds | The new question it raises |
|:-----:|------|--------------|----------------------------|
| 1 | Static | Text and pictures | Is it accurate, and are we allowed to use it? |
| 2 | Interactive | Simulations, quizzes, search, links | Do the interactive parts work correctly, and can every student use them? |
| 3 | Adaptive | Records each student's progress and recommends what to study next | What data is collected about our students, and who decides what they see? |
| 4 | Chatbot | An AI assistant that answers students' questions | What happens when the AI is wrong, and where do students' questions go? |
| 5 | Autonomous AI | AI writes new lessons for each student as they learn | How can anyone review material that did not exist until a student asked for it? |

Read the [background section](#part-1-background-you-need-first) first if the
terms *intelligent textbook*, *open educational resources* or *Creative
Commons license* are new to you. Then read the section for each level up to
the highest level you are considering. [Part 3](#part-3-questions-that-apply-at-every-level)
covers questions that apply at every level, and
[Part 4](#part-4-writing-your-policy) shows how to turn your answers into a
policy. A [glossary](#glossary) at the end defines every technical term.

---

## Part 1: Background you need first

### What is an intelligent textbook?

An **intelligent textbook** is a textbook delivered as a website instead of a
printed book or a PDF. Because it is a website, it can do things paper
cannot: it can contain simulations that students control, quizzes that check
their own answers, a search box, and links between related ideas. At the
higher levels it can also remember what a student has done and respond to
it.

Most intelligent textbooks are built on a **learning graph**: a map of every
concept the course teaches and which concepts must be learned before others.
For example, in a physics book, "velocity" depends on "distance" and "time."
The learning graph is what lets the book, and the teacher, see which ideas a
lesson depends on.

Many intelligent textbooks today are written with the help of AI tools, then
reviewed and edited by people. This matters for accuracy (Part 2) and for
copyright (below).

The five-level model used in this guide was first described on the
[Intelligent Textbooks](https://dmccreary.github.io/intelligent-textbooks/concepts/five-levels-of-intelligent-textbooks/)
site. It is modeled on the way the auto industry describes levels of
self-driving cars: each level hands more decisions from people to software.

### What are open educational resources (OER)?

**Open educational resources** are teaching and learning materials that
anyone may use, copy, change and share at no cost, because the copyright
holder has given everyone permission in advance. That permission is called
an **open license**. UNESCO's
[2019 Recommendation on OER](https://www.unesco.org/en/legal-affairs/recommendation-open-educational-resources-oer)
uses this definition, and it is the one most schools and colleges follow.

"Free to read" is not the same as "open." A publisher's website that lets
students read a book without paying is free, but you usually may not copy it,
change it or post it in your own course site. An open resource lets you do
all of those things. A common way to describe these permissions is the
[five Rs](https://opencontent.org/definition/):

| Permission | What it lets you do | Example |
|------------|---------------------|---------|
| **Retain** | Keep your own copy, forever | Download the book so a price change or a closed website cannot take it away |
| **Reuse** | Use it in class, on a website, in a study guide | Post a chapter in your learning management system |
| **Revise** | Change it | Fix an error, add a local example, translate it |
| **Remix** | Combine it with other open material | Build one course text from three open books |
| **Redistribute** | Share your copy or your changed version | Give your revised version to another school |

#### Why schools and colleges adopt OER

- **Cost to students and families.** Students pay nothing for the materials.
  In college courses, the cost of commercial textbooks and access codes is a
  well-documented barrier, and some students skip buying them entirely.
- **Day-one access.** Every student has the full book on the first day of
  class, including students waiting for financial aid.
- **Control over content.** Your teachers can correct errors immediately,
  add local examples, align the book to your standards, and remove material
  you do not teach. You do not have to wait for the next edition.
- **No forced upgrades.** No publisher can retire the edition you rely on or
  change the price after you adopt.
- **Student results.** Research on OER generally finds that students learn
  as well as, or better than, with commercial books. One widely cited study
  at the University of Georgia (Colvard, Watson and Park, 2018) found higher
  grades and fewer withdrawals after courses switched to OER, with the
  largest gains for lower-income and part-time students.

#### What OER does not guarantee

Being open says nothing about quality. An open book can be excellent or full
of errors, just like a commercial one. Open materials also need someone to
maintain them: fix errors, update outdated material, and keep the website
running. Commercial publishers charge partly for that work. With OER, your
organization or a community of users usually does it. Part 3 covers how to
plan for it.

Good places to see reviewed open textbooks include the
[Open Textbook Library](https://open.umn.edu/opentextbooks), where faculty
publish reviews of each book. For K-12 core materials,
[EdReports](https://www.edreports.org/) publishes independent reviews of
whether materials are aligned to standards (it reviews commercial and open
materials alike).

### Copyright basics for intelligent textbooks

**Copyright** is the legal right of a creator to control who may copy, change
and share their work. In the United States, copyright applies automatically
the moment a work is created. Nobody needs to register it or put a ©
symbol on it. For works created by an individual today, copyright lasts for
the author's lifetime plus 70 years.

That means the default answer to "can we copy this?" is **no**, unless one of
these is true.

1. **You have permission.** Either you asked and received it, or the work
   carries a license that grants it (see Creative Commons below).
2. **The work is in the public domain.** The **public domain** is the set of
   works that no one owns, such as works whose copyright has expired and
   most works created by US federal government employees as part of their
   jobs. Anyone may use them for any purpose.
3. **Your use is a fair use.** **Fair use** is a part of US copyright law
   that allows limited use without permission, for purposes such as
   teaching, commentary and research. Whether a particular use is fair
   depends on four factors, including how much you use and whether it hurts
   the market for the original. Fair use is decided case by case. It is not
   a blanket permission for education. See the
   [US Copyright Office's fair use page](https://www.copyright.gov/fair-use/).

#### Creative Commons licenses

Most OER, including most intelligent textbooks, use a
[Creative Commons license](https://creativecommons.org/share-your-work/cclicenses/).
**Creative Commons** is a nonprofit that publishes a set of standard open
licenses that any author can apply to their work. Each license is built from
a few elements:

| Element | Short name | What it requires |
|---------|-----------|------------------|
| Attribution | BY | Give credit to the creator. Every Creative Commons license except CC0 requires this |
| ShareAlike | SA | If you change it and share your version, share it under the same license |
| NonCommercial | NC | Do not use it mainly to make money |
| NoDerivatives | ND | Share it only unchanged |

For example, **CC BY-NC-SA** (the license this site uses) means: give
credit, do not sell it, and share your changes under the same license.
**CC0** is a way for an author to place a work in the public domain.

Two practical notes:

- **Licenses with ND are not fully open.** You can share the book, but you
  cannot fix an error or add a local example and share your version.
- **NC can matter in unexpected places.** It can limit arrangements such as
  a company selling printed copies or bundling the book with a paid
  product. Check with your library or counsel before any arrangement in
  which someone makes money from the material.

#### Giving credit correctly

When you use or change open material, credit it with the **title, author,
source and license**, for example: *"Ohm's Law" by Jane Example, from Basic
Electronics, licensed under CC BY 4.0. Changes: added local examples.*
Librarians often call this the TASL rule (Title, Author, Source, License).

#### Copyright questions that are new with intelligent textbooks

- **Who owns material written with AI?** The US Copyright Office has stated
  that material generated entirely by AI, without enough creative control
  by a person, cannot be protected by copyright. Material in which a person
  selected, arranged or substantially edited AI output can be protected, to
  the extent of the human contribution. See the Copyright Office's
  [AI resources](https://www.copyright.gov/ai/). This is an area of active
  legal change, so check the current guidance.
- **Was the AI trained on copyrighted material?** Most large AI systems were
  trained on large amounts of text from the internet, including copyrighted
  books. Courts are still deciding how copyright law applies to this.
  For your organization, the practical question is narrower: does the
  author or vendor stand behind the content, and will they fix or remove
  anything found to copy another work too closely?
- **Who owns what your teachers create?** If your teachers write or revise
  textbook material, your organization's intellectual property policy (and
  any union contract) decides who owns it and whether it may be shared
  openly. Settle this before teachers start writing.
- **Do not upload copyrighted books into AI tools.** Pasting or uploading a
  commercial textbook into an AI service to "make it interactive" may break
  the publisher's license terms, even if your organization paid for the
  book.

---

## Part 2: The five levels, one at a time

Each section below explains what the level is, gives an example, lists the
key questions to ask, and describes what good practice looks like.

### Level 1: Static textbooks

**What it is.** Text and pictures, read from start to finish, the same for
every student. A printed book, a PDF or a simple web page is Level 1. Most
textbooks in use today are at this level.

**Example.** An open biology textbook published as a website, with chapters,
diagrams and end-of-chapter questions printed in the text.

**What is new.** Nothing is new compared with what you already do. That is
the point: every question you already ask of a printed textbook applies to
every intelligent textbook, at every level. These are the foundation.

#### Key questions at Level 1

**Is it accurate?**

- Who wrote it, and what are their qualifications in the subject?
- Was it reviewed by subject-matter experts who were not the authors?
  Is there a record of that review?
- If AI tools helped write it, which parts, and how was AI-written text
  checked? AI tools can produce text that reads confidently but is wrong
  (see [Level 4](#level-4-textbooks-with-a-chatbot) for why).
- How are errors reported, and how fast are they fixed? Can you see a list
  of past corrections?
- When was it last updated? Is the content current for fast-moving subjects?

**Is it good for our students?**

- Does it cover our standards or course outcomes? Map it before adopting.
- Is the reading level right for our students?
- Does it represent people and perspectives fairly, and avoid stereotypes?
- Are the examples and practice problems good enough to learn from?

**Are we allowed to use it?**

- What is the license? Does it allow us to change the material (no ND)?
- Are all the images, figures and quotations properly licensed and credited?
  A book can carry an open license while containing a figure that was
  borrowed without permission.

**Can every student use it?** See
[Accessibility](#accessibility-every-student-must-be-able-to-use-it) in Part 3.

#### Good practice at Level 1

- A named review team approves the book before adoption, using a written
  checklist or rubric.
- There is an easy way for teachers and students to report errors, and
  corrections are logged with dates.
- **Version control** is used. Version control is software that records
  every change made to a document: what changed, who changed it and when.
  Many intelligent textbooks are kept in a public version-control service
  (such as GitHub), so anyone can see the full history of every page.
  This is a strong accuracy safeguard, because nothing can change silently.

### Level 2: Interactive textbooks

**What it is.** A Level 1 book plus interactive parts: simulations, self-check
quizzes, a search box, a glossary with definitions that pop up, embedded
videos and links to outside sources.

**Example.** A physics chapter on circuits includes a small simulation
(often called a **MicroSim**) where students drag a slider to change a
resistor and watch the current change. Each section ends with a five-question
quiz that tells students right away which answers were correct.

**What is new.** The book now contains **software**, not just words. Software
can be wrong in ways that are harder to spot than a typo. And because the
book is a website, it may also be measuring how it is used.

#### Key questions at Level 2

**Do the interactive parts work correctly?**

- Has a subject-matter expert tested each simulation with known values? A
  simulation can look polished and still use the wrong formula, the wrong
  units or a misleading scale.
- Do the quiz answers and explanations match the text? Are any quiz
  questions ambiguous or have more than one defensible answer?
- Does each simulation say what it simplifies? Every model leaves things
  out. Students should be told what.

**Will it keep working?**

- Do the links to outside websites still work? Who checks them?
- Does the book depend on outside services (video sites, fonts, code
  libraries) that could disappear or change?
- Does it work on the devices our students actually have, including older
  Chromebooks and phones? Does it work with a slow internet connection?
  Can it be used offline?

**Can every student use the interactive parts?** Simulations are often the
hardest part of a book to make accessible. Can they be used with a keyboard
alone? Is there a text description of what the simulation shows for a
student who cannot see it?

**Is anything being measured?** Many websites use **analytics**: tools such as
Google Analytics that count how many people visit each page and how long they
stay. At Level 2 these counts should be **anonymous**, meaning they cannot be
tied to a particular student. Ask whether the book uses analytics, which
tool, and whether any student is ever identified.

#### Good practice at Level 2

- Every simulation has a short written description of what it models, what
  it leaves out, and how it was tested.
- Each simulation has a status that shows whether a person has reviewed and
  approved it.
- Analytics, if used, are anonymous and disclosed on the site.

### Level 3: Adaptive textbooks

**What it is.** This is the level where something important changes. An
adaptive textbook **records what each individual student does** (which pages
they read, which quiz questions they got right or wrong, how long they spent)
and uses that record to **recommend what the student should do next**. Two
students using the same adaptive book may see different review material,
different practice problems or a different order of sections.

**Example.** A student answers three quiz questions on fractions incorrectly.
The book notes this, marks "adding fractions" as not yet mastered, and
suggests a review section and extra practice before the next chapter. The
teacher can see a dashboard showing which concepts each student has
mastered.

**What is new.** The book now collects **student data**, and software is now
making **decisions** about what a student sees. Everything below follows from
those two facts. Levels 1 and 2 can be used with no information about any
individual student. Level 3 cannot.

#### How the data is collected

Adaptive books typically record each student action as a short statement,
such as *"Student 4417 answered question 3 in the fractions quiz incorrectly
at 10:42 on March 3."* A common standard for these statements is the
**Experience API (xAPI)**. The statements are stored in a database called a
**learning record store (LRS)**. Over a semester, these records add up to a
detailed picture of how each student learns, where they struggle, and when
they study.

That picture can be very helpful to a teacher. It is also sensitive
information about a minor or a young adult, and it is protected by law.

#### The laws that apply

- **FERPA** (the Family Educational Rights and Privacy Act) is the main US
  federal law protecting student **education records**. Records an adaptive
  textbook keeps about an identifiable student are likely education
  records. FERPA gives parents (and students once they turn 18 or enter
  college) the right to see those records and limits who else may see them.
  A school may share them with a vendor only under specific conditions,
  generally when the vendor acts on the school's behalf and under its
  control. See the US Department of Education's
  [Student Privacy site](https://studentprivacy.ed.gov/).
- **COPPA** (the Children's Online Privacy Protection Act) applies to online
  services that collect personal information from children **under 13**. It
  generally requires parental consent; schools may consent on parents'
  behalf only for educational use. The Federal Trade Commission enforces
  COPPA and updated its rule in 2025.
- **State laws.** Many states, including Minnesota, have their own student
  data privacy laws that add rules for companies that provide technology to
  schools. Ask your data privacy officer or counsel which apply.
- **Outside the US**, laws such as Europe's GDPR set their own, often
  stricter, requirements.

#### Key questions at Level 3

**About the data:**

- Exactly what is recorded about each student? Ask for a list.
- Is the data tied to a student's name, or to a code? Who holds the key
  that links the code to the name?
- Where is the data stored, and who can see it: teachers, administrators,
  the vendor, anyone else?
- How long is it kept, and how is it deleted? Is it deleted when the student
  leaves?
- Is it ever sold, shared or used to build other products? Is it used to
  train AI systems?
- What happens if there is a data breach? Who is notified, and how fast?
- Can a parent or student see the data and ask for corrections?
- Is there a signed **data privacy agreement** with the vendor? A data
  privacy agreement is a contract that states what the vendor may and may
  not do with student data.

**About the recommendations:**

- How does the book decide what to recommend? Is the rule explained in
  plain language?
- Can the teacher see and override every recommendation?
- Can students choose to skip a recommendation and move on?
- Could the system unfairly label or hold back some students? A system that
  decides a student is "behind" can keep giving that student easier work,
  which can become a self-fulfilling prophecy. Has anyone checked whether
  recommendations differ by student group?
- Are the recommendations used for grading or placement? (They should not be
  without a separate review.)

#### Good practice at Level 3

- Collect only the data needed for a specific learning purpose
  (**data minimization**), and write that purpose down.
- Use codes instead of names wherever possible.
- Tell students and families, in plain language, what is collected and why.
- Teachers keep the final say: the book recommends, a person decides.
- Delete data on a published schedule.
- Consider whether you need Level 3 at all. A Level 2 book with good
  self-check quizzes gives students much of the same feedback without
  storing anything about them.

### Level 4: Textbooks with a chatbot

**What it is.** A Level 4 book adds a **chatbot**: a box where a student can
type a question in ordinary language, such as *"Why does the current go down
when the resistance goes up?"*, and get an answer written for them on the
spot. The chatbot is powered by a **large language model (LLM)**, the same
kind of AI behind tools such as ChatGPT, Claude and Gemini.

**Example.** A student studying for a chemistry test asks the book's
assistant to explain the difference between ionic and covalent bonds using
cooking examples. The assistant answers, points to the relevant section of
the book, and offers a practice question.

**What is new.** Every earlier level shows students material that a person
wrote or approved in advance. At Level 4, students receive **answers that no
person has reviewed**, generated at the moment they ask. And students may
type things into the chatbot that they would never say to a teacher.

#### Why AI answers can be wrong

A large language model writes by predicting which words are likely to come
next, based on enormous amounts of text it was trained on. It does not look
facts up the way a person checks a reference book. Most of the time this
produces correct, fluent answers. Sometimes it produces an answer that is
fluent, confident and wrong. This is called a **hallucination**. A
hallucination can be a made-up fact, a wrong calculation, or a citation to a
source that does not exist.

Well-designed textbook chatbots reduce this risk by **grounding** their
answers: before answering, the system retrieves the relevant passages from
the reviewed textbook (and its learning graph) and instructs the model to
answer only from them. Grounding reduces errors a great deal but does not
eliminate them.

#### Key questions at Level 4

**Accuracy:**

- Is the chatbot grounded in the reviewed textbook? What does it do when a
  question is outside the book: answer anyway, or say it does not know?
- Does it show students which section of the book its answer came from, so
  they can check?
- Has anyone tested it with real student questions, including tricky and
  off-topic ones, and measured how often it is wrong?
- How can a student or teacher flag a wrong answer, and who reviews the flags?

**Student safety and data:**

- Where do students' questions go? Which company runs the AI model?
- Are conversations stored? For how long, and who can read them?
- Does the AI company use students' conversations to train or improve its
  models? (Some do unless a contract forbids it.)
- What is the minimum age? Many AI services require users to be at least 13,
  and some require parental permission for anyone under 18.
- What does the chatbot do if a student types something that suggests they
  are in danger or being harmed? Who is alerted?
- Does it refuse inappropriate requests, and has that been tested?

**Teaching and learning:**

- Does the chatbot help students learn, or does it just give them answers to
  homework? Can it be set to explain and ask questions rather than solve
  problems outright?
- How does this fit your existing academic integrity policy and any AI-use
  policy your organization has already adopted?
- Do teachers know what the chatbot tells their students?

#### Good practice at Level 4

- The chatbot is grounded in the reviewed book and says when it does not
  know.
- Every answer cites the section it came from.
- Students are told, every time, that they are talking to an AI that can be
  wrong.
- Conversation data is covered by the same data privacy agreement as Level 3,
  with an explicit ban on using it to train AI models.
- The chatbot is tested before launch and spot-checked during the term.

### Level 5: Autonomous AI textbooks

**What it is.** At Level 5, AI does not just answer questions about a fixed
book. It **writes new lessons, examples and practice problems for each
student** as they learn, and decides on its own what the student should
learn next. In effect, every student has a different book.

**Example.** A student who loves basketball gets a statistics unit built
entirely around player data, written for them that morning, with practice
problems generated to target the exact mistakes they made yesterday.

**What is new.** At every earlier level, a person can review the material
before students see it. At Level 5, **the material does not exist until a
student needs it**, so no person can review all of it in advance. The book's
decisions about what each student learns are also made largely by software.

As of 2026, true Level 5 textbooks are mostly a goal, not a product. Many
products describe themselves in Level 5 terms, so it is worth being able to
recognize the questions now.

#### Key questions at Level 5

- How is quality controlled when content cannot be reviewed in advance? Is a
  sample of generated lessons reviewed by people regularly, and are the
  results published?
- What limits are placed on what the AI may generate? Is it tied to the
  learning graph and your standards, or can it teach anything?
- Who is accountable when a generated lesson is wrong, biased or
  inappropriate: the vendor, the teacher or the organization?
- Can a teacher see exactly what each student was shown?
- How does the system decide what a student learns next, and can a teacher
  override it?
- Because each student's book is unique, how do you know all students covered
  the same required material?
- All of the Level 3 and Level 4 data questions apply, usually more so: a
  Level 5 system needs a detailed profile of each learner to work.

#### Good practice at Level 5

- Pilot on a small scale, in a low-stakes setting, with close teacher
  involvement.
- Generated content stays within the learning graph and the organization's
  standards.
- People review a sample of generated content on a fixed schedule.
- A complete record of what each student saw is kept for teacher review,
  and deleted on the same schedule as other student data.
- Required content is checked against the learning graph, so every student
  covers it.

---

## Part 3: Questions that apply at every level

### Accuracy and quality: who checks, and how?

Your organization's confidence in any textbook comes from its **review
process**, not from its level. Before adopting at any level, decide:

- **Who reviews.** At least one subject-matter expert who did not write the
  material, plus someone who knows your students (a classroom teacher).
- **What they check.** Use a written rubric: accuracy, alignment to
  standards, reading level, fair representation, quality of examples and
  practice, accessibility and licensing.
- **How errors are handled after adoption.** A simple reporting method, a
  named person responsible for fixing errors, and a target time to fix them
  (for example, factual errors within two weeks).
- **How changes are tracked.** Version control or a dated change log.

One advantage of open intelligent textbooks is that your own teachers can
fix errors instead of waiting for a publisher. Plan who will do this and
give them time to do it.

### Accessibility: every student must be able to use it

**Accessibility** means that students with disabilities can use the material
as fully as other students: for example, students who use a screen reader,
who cannot use a mouse, who are deaf or hard of hearing, or who need larger
text.

The common technical standard is the
[Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/),
version 2.1, level AA. In 2024 the US Department of Justice adopted a
[rule under the Americans with Disabilities Act](https://www.ada.gov/resources/2024-03-08-web-rule/)
requiring the web content of state and local governments, which includes
public schools and public colleges, to meet that standard. In April 2026 the
deadlines were extended to April 2027 or April 2028, depending on the size
of the government the school or college belongs to. Ask your accessibility
coordinator which date applies to you.

Ask every author or vendor for an accessibility report, and have someone test
the material with a keyboard and a screen reader, especially the simulations.

### Equity and access

- Do all students have a suitable device and reliable internet, at school
  and at home?
- Is there a printable or offline version for students who need one?
- Does the book work for English learners (for example, with translation)?

### Cost and sustainability

Open textbooks cost students nothing, but they are not free to your
organization. Plan for:

- Teacher time to review, adapt and maintain the book.
- Hosting the website, if you host your own copy.
- Training for teachers.
- At Levels 3 and up: data storage, security and privacy review.
- At Levels 4 and 5: ongoing fees for the AI service, which often depend on
  how many questions students ask.

### Avoiding lock-in

- Can you download a complete copy of the book and keep using it if the
  vendor closes or raises prices?
- At Level 3 and up, can you get your students' data back in a standard
  format (such as xAPI), and have it deleted from the vendor's systems?

### Teacher preparation

Teachers need time to learn the book before students use it, especially the
simulations, the teacher dashboard (Level 3) and the chatbot (Level 4).
Teachers should know what students are seeing and be able to explain the
limits of the tools.

---

## Part 4: Writing your policy

### Step 1: Decide the highest level you will allow

Your policy can allow different levels for different situations. A common
starting point:

| Level | Suggested approach for most organizations today |
|:-----:|------------------------------------------------|
| 1 | Allowed, with the usual instructional materials review |
| 2 | Allowed, with testing of interactive parts and an accessibility check |
| 3 | Allowed after a data privacy review and a signed data privacy agreement |
| 4 | Allowed as a pilot, after Level 3 approvals plus testing of the chatbot and a check against your AI-use policy |
| 5 | Pilot only, with board or senior leadership approval |

### Step 2: Name a review team

Include a subject-matter expert, a classroom teacher, a librarian or OER
coordinator (if your organization has one), your accessibility coordinator,
and, for Level 3 and up, your data privacy officer or technology director.
For K-12, consider including a parent representative.

### Step 3: Write the policy sections

A responsible-use policy for intelligent textbooks usually includes:

1. **Purpose and scope.** Which materials, courses and grade levels it covers.
2. **Definitions.** The five levels and the key terms (you may adapt the
   [glossary](#glossary) below).
3. **Review and approval.** Who reviews at each level, using which rubric,
   and who approves.
4. **Accuracy and corrections.** How errors are reported, fixed and logged.
5. **Copyright and licensing.** Preferred licenses, credit requirements, and
   who owns material your staff create.
6. **Accessibility.** The standard (WCAG 2.1 AA) and how it is checked.
7. **Student data** (Levels 3 to 5). What may be collected, data privacy
   agreements, retention, deletion and family access.
8. **AI use** (Levels 4 and 5). Grounding, disclosure to students, age
   limits, safety responses, a ban on training with student data, and how
   this connects to your existing AI-use policy.
9. **Human oversight.** Teachers can see and override recommendations and
   AI-generated content.
10. **Review of the policy.** Who reviews it and how often (at least yearly,
    because the technology changes quickly).

Many school districts already have, or are adopting, a policy on staff and
student use of AI. Your intelligent textbook policy should refer to it rather
than repeat or contradict it.

### Step 4: Start small

Pilot a new level in a few classrooms for one term, gather what teachers and
students found, fix the problems, and only then expand.

### Checklist: questions to ask an author or vendor

Bring this list to any conversation about adopting an intelligent textbook.
Ask the questions for every level up to the level of the product.

| Level | Questions |
|:-----:|-----------|
| 1 | Who wrote and reviewed it? How are errors reported and fixed? What is the license? Are all images properly licensed? When was it last updated? |
| 2 | How was each simulation tested? Does it meet WCAG 2.1 AA? Which devices does it support? Does it work offline? Does it use analytics, and are they anonymous? |
| 3 | Exactly what student data is collected? Where is it stored, who can see it, and when is it deleted? Will you sign our data privacy agreement? How are recommendations made, and can teachers override them? |
| 4 | Which AI model is used, and who runs it? Is the chatbot grounded in the book? How often is it wrong, and how do you know? Are conversations stored or used for training? What is the minimum age? What happens if a student indicates they are in danger? |
| 5 | How is generated content reviewed? What limits what the AI can generate? Who is accountable for errors? Can teachers see everything each student was shown? |

---

## Glossary

**Accessibility**
: The degree to which students with disabilities can use material as fully
  as other students.

**Adaptive textbook**
: A Level 3 textbook that records each student's activity and uses it to
  recommend what the student should do next.

**Analytics**
: Software that measures how a website is used, such as how many people
  visit each page. Anonymous analytics cannot be tied to an individual.

**Chatbot**
: A program that answers questions typed in ordinary language. In a Level 4
  textbook, the chatbot is powered by a large language model.

**COPPA**
: The Children's Online Privacy Protection Act, the US federal law that
  limits how online services collect personal information from children
  under 13.

**Copyright**
: The legal right of a creator to control copying, changing and sharing of
  their work. In the US it applies automatically when a work is created.

**Creative Commons license**
: One of a set of standard open licenses published by the nonprofit Creative
  Commons, built from the elements BY, SA, NC and ND.

**Data minimization**
: Collecting only the student data needed for a stated purpose.

**Data privacy agreement**
: A contract between a school or college and a vendor that limits what the
  vendor may do with student data.

**Experience API (xAPI)**
: A technical standard for recording learning activities as short
  statements, such as "student answered question 3 incorrectly."

**Fair use**
: A part of US copyright law that allows limited use of copyrighted work
  without permission, decided case by case using four factors.

**FERPA**
: The Family Educational Rights and Privacy Act, the US federal law that
  protects student education records.

**Grounding**
: Making an AI system answer from a specific, reviewed source (such as the
  textbook) rather than from its general training.

**Hallucination**
: An answer from an AI system that sounds confident but is false, such as a
  made-up fact or a citation to a source that does not exist.

**Intelligent textbook**
: A textbook delivered as a website that can include interactive content
  and, at higher levels, respond to individual students.

**Large language model (LLM)**
: An AI system trained on very large amounts of text that writes answers by
  predicting likely next words.

**Learning graph**
: A map of the concepts a course teaches and which concepts must be learned
  before others.

**Learning record store (LRS)**
: A database that stores xAPI statements about students' learning activity.

**MicroSim**
: A small interactive simulation, embedded in a textbook page, that lets a
  student explore one concept.

**Open educational resources (OER)**
: Teaching and learning materials that are free to use and are openly
  licensed, so anyone may keep, use, change, combine and share them.

**Open license**
: A license in which the copyright holder gives everyone permission in
  advance to use, change and share a work.

**Public domain**
: Works that no one owns, which anyone may use for any purpose.

**Version control**
: Software that records every change to a set of documents: what changed,
  who changed it and when.

**WCAG**
: The Web Content Accessibility Guidelines, the common technical standard
  for accessible websites.

---

## Sources and further reading

- Colvard, N. B., Watson, C. E., and Park, H. (2018). The Impact of Open
  Educational Resources on Various Student Success Metrics. *International
  Journal of Teaching and Learning in Higher Education*, 30(2).
- Creative Commons. [About CC Licenses](https://creativecommons.org/share-your-work/cclicenses/).
- EdReports. [Independent reviews of K-12 instructional materials](https://www.edreports.org/).
- Intelligent Textbooks. [The Five Levels of Intelligent Textbooks](https://dmccreary.github.io/intelligent-textbooks/concepts/five-levels-of-intelligent-textbooks/).
- Open Content. [Defining the "Open" in Open Content and Open Educational Resources](https://opencontent.org/definition/).
- Open Textbook Library. [Reviewed open textbooks](https://open.umn.edu/opentextbooks).
- UNESCO. [Recommendation on Open Educational Resources (2019)](https://www.unesco.org/en/legal-affairs/recommendation-open-educational-resources-oer).
- US Copyright Office. [Copyright and Artificial Intelligence](https://www.copyright.gov/ai/).
- US Copyright Office. [Fair Use Index](https://www.copyright.gov/fair-use/).
- US Department of Education. [Student Privacy Policy Office](https://studentprivacy.ed.gov/).
- US Department of Justice. [Fact Sheet: New Rule on the Accessibility of Web Content and Mobile Apps](https://www.ada.gov/resources/2024-03-08-web-rule/).
- W3C. [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/).

*This guide is general information, not legal advice. Consult your
organization's counsel about the laws that apply to you.*
