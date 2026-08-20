# Advising Students About CS in the LLM Era

Use this advisor guide when a student asks whether they still need to study Computer Science now that a large language model (LLM) can generate code. It supplies a clear explanation, advising questions, and course-planning implications. It is not meant to be handed to students as a stand-alone reading assignment.

The central point is simple: **LLMs change the tools used to build software; they do not remove the need to understand, design, test, secure, maintain, or take responsibility for software systems.** Be candid that AI is changing entry-level work, hiring expectations, and the skills students will need. Do not turn that uncertainty into the false conclusion that “the machine writes code, so learning CS is pointless.”

## A concise explanation advisors can use

> An LLM can produce plausible code from a request. That is useful. But someone still has to decide what the software should do, recognize whether the answer is correct, test it, make it work with everything else, protect data, and fix it when it breaks. Computer Science teaches the judgment behind those decisions. AI may help you write a first draft of code; it does not make engineering responsibility disappear.

Adapt the wording to the student's background. Do not imply that LLM output is worthless, or that a CS degree is the only way to work with AI. The point is that the meaningful technical work lies beyond accepting the first output.

## Reasons CS remains important

Use the reasons below to support the conversation; choose the ones that fit the student's question.

Computer Science develops the judgment needed to work with LLM output: understanding computation, data structures, algorithms, systems, networks, databases, security, and software design, then using those ideas to decide what to build and how to check it. The current [ACM/IEEE-CS/AAAI CS2023 guidance](https://csed.acm.org/knowledge-areas/) treats AI as one knowledge area alongside software development, algorithms, systems, security, data, human-computer interaction, and mathematical/statistical foundations. AI belongs *inside* modern CS; it is not a replacement for the rest of it.

## What becomes more important, not less

Explain that a capable LLM user still needs enough technical knowledge to:

 - break an ambiguous problem into precise requirements;
 - recognize when generated code is incomplete, inefficient, fragile, or simply wrong;
 - test behavior, diagnose failures, and debug code they did not write line by line;
 - choose appropriate algorithms, data representations, and system boundaries;
 - understand databases, operating systems, networks, cloud services, and security rather than treating them as magic;
 - protect confidential data and evaluate whether an AI tool may be used for a task at all;
 - explain a technical decision to teammates, users, managers, and future maintainers; and
 - take responsibility for a production result instead of saying, “the AI wrote it.”

That is engineering work. A student who only copies an answer from an LLM may obtain a short-term result; a student who can explain, test, adapt, and improve that result is building durable skill.

## Help students use LLMs as tools, not academic shortcuts

Encourage students to use AI tools in the same way they should use a calculator, IDE, debugger, documentation, or search engine: intentionally and with enough understanding to check the output. The course instructor’s policy controls whether a particular use is permitted.

Useful, policy-permitting uses can include asking for an explanation of an error message, generating a small test case, comparing alternative implementations, or practicing an interview-style explanation. Harmful uses include submitting code the student cannot explain, bypassing the learning objective of an assignment, entering private course, employer, or personal data into an unapproved tool, or accepting generated security advice without verification.

The [NIST Generative AI Profile](https://www.nist.gov/itl/ai-risk-management-framework) emphasizes that organizations need to manage the distinctive risks of generative AI. That is a practical reason to strengthen—not skip—security, testing, data, ethics, and systems knowledge.

## Apply the conversation to advising

### Program and credential selection

Do not recommend a student abandon the MC Computer Science AA because they want to work with AI. A technical AI, software, systems, or data path still benefits from the CS sequence: programming, discrete mathematics, calculus, linear algebra, statistics, data structures, algorithms, and systems. Use [Choosing an MC Program or Credential](https://github.com/sandrofouche/AdvisingWiki/wiki/Choosing-an-MC-Program-or-Credential) and [Cybersecurity and AI Advising](https://github.com/sandrofouche/AdvisingWiki/wiki/Cybersecurity-and-AI-Advising) to distinguish building AI systems from applying AI in an information, business, design, or policy context.

### Course planning

Students may reasonably want an AI-related project or elective, but it should complement—not displace—the prerequisite sequence. In particular, linear algebra, statistics, programming fluency, data structures, and algorithms are not old-fashioned obstacles to “real AI”; they are part of understanding what an AI system is doing and where it may fail.

### Career and portfolio conversations

Students should expect employers to ask not just whether they have used AI tools, but whether they can build, verify, and maintain systems with them. Encourage a portfolio or resumé description that states the problem, the student’s technical choices, the verification performed, and the outcome. “Used ChatGPT” is not a technical accomplishment. “Designed tests, identified failures in a generated approach, and delivered a working feature” may be.

The labor market will change unevenly, and no advisor should promise a particular outcome. However, the U.S. Bureau of Labor Statistics still projects 15% growth in employment for software developers, quality-assurance analysts, and testers from 2024 to 2034. [BLS Occupational Outlook Handbook](https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm) Use current career-services resources for local job-search advice rather than treating a national projection as a placement guarantee.

## Questions that move the conversation forward

 - What do you think the programmer or engineer is responsible for after code is generated?
 - If an answer looks convincing but is wrong, unsafe, or violates a requirement, how will you know?
 - Would you trust code handling your bank account, medical record, or grades if nobody could explain or test it?
 - Which part interests you: building AI systems, using AI to solve problems in a field, or avoiding programming altogether?
 - Are you willing to learn enough programming and mathematics to evaluate the tools you use?

The goal is not to win an argument about AI. It is to move the student from a vague claim about automation to a realistic understanding of what technical work requires, and then to an appropriate MC program and course plan.

## Related advisor references

 - [Cybersecurity and AI Advising](https://github.com/sandrofouche/AdvisingWiki/wiki/Cybersecurity-and-AI-Advising)
 - [Choosing an MC Program or Credential](https://github.com/sandrofouche/AdvisingWiki/wiki/Choosing-an-MC-Program-or-Credential)
 - [Course Planning and Prerequisites](https://github.com/sandrofouche/AdvisingWiki/wiki/Course-Planning-and-Prerequisites)
 - [Career Advising for Computing Students](https://github.com/sandrofouche/AdvisingWiki/wiki/Career-Advising)
 - [Engineering Portfolio and Project Guide](https://github.com/sandrofouche/AdvisingWiki/wiki/Engineering-Portfolio-and-Project-Guide) — student-facing resource

Last reviewed: August 2026
