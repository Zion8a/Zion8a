# Hi, I'm Johan Larsson

**Software Testing Student · Quality Engineering · Test Automation · AI Evaluation**

Stockholm, Sweden | Looking for a LIA internship from May 2027

Before moving into software testing, I worked with sports development, project management, coaching and education. I've also sailed professionally and coached competitive climbers.

Much of that experience involved observing, questioning assumptions, understanding risks and finding ways to improve things.

Today, I'm studying software testing at EC Utbildning in Stockholm, with graduation planned for 2028.

I'm particularly interested in what happens when traditional software, AI, automation and human decision-making become part of the same system.

## Selected projects

### Bidragsassistenten — Testing an AI assistant

[Repository](https://github.com/Zion8a/bidragsassistenten) | [Evaluation report (Swedish)](https://github.com/Zion8a/bidragsassistenten/blob/main/rapporter/RAPPORT-app0.2.md)

Can an association trust the advice it receives from an AI assistant when deciding whether to apply for funding?

I created a fictional grant scheme and evaluated a local AI assistant against explicit business rules.

The evaluation of app version 0.2 included:

- 12 test cases and 36 documented executions.
- Manual testing, API-driven testing and automated browser testing.
- 21 passed and 15 failed executions.
- Four findings observed in all three test rounds.
- Two findings assessed as high severity.

My release recommendation was to hold back the evaluated version.

The results apply to the selected test cases and model configuration, not to AI systems in general.

**Technologies:** Python, Ollama, Playwright, structured evaluation and risk-based testing.

### QA Scout — From observation to evidence

QA Scout is a local web testing prototype I started to explore a question:

**When is an observation actually a bug?**

It combines a browser-based scanner, an Edge extension and a local application for investigating observations, recording verification attempts and preparing evidence for human review.

Building it has given me practical experience with:

- Exploratory testing and browser automation.
- Reproduction and evidence handling.
- Privacy-aware data collection.
- Working with coding agents and reviewing their contributions.
- Keeping automated observations separate from human bug decisions.

The repository is currently private. A demonstration or reviewer access can be discussed on request.

**Technologies:** TypeScript, Playwright, Node.js, Microsoft Edge and GitHub Actions.

### Evidence Transcriber — AI provenance and qualification

[Repository](https://github.com/Zion8a/evidence-transcriber) | [AI qualification experiment](https://github.com/Zion8a/evidence-transcriber/blob/master/docs/ai-native-qualification-eval-0-final-report.md)

A Windows transcription application that preserves the original recording, raw machine transcript and human-edited transcript as separate layers.

A particularly interesting part of this project was a bounded experiment in AI-assisted software qualification.

During an early run, an AI agent claimed that a critical property had been verified without sufficient deterministic evidence. The qualification layer correctly reported it as NOT VERIFIED.

The experiment explores how AI can select and adapt test actions while deterministic test oracles retain authority over critical PASS/FAIL conclusions.

**Technologies:** TypeScript, Electron, Whisper, FFmpeg and AI-assisted qualification.

### Project Compass — Product quality and risk

[Repository](https://github.com/Zion8a/project-compass) | [Live demo](https://project-compass-seven.vercel.app/) | [Test strategy](https://github.com/Zion8a/project-compass/blob/master/docs/test-strategy.md)

A project management MVP focused on purpose, responsibility, risks, decisions and project clarity.

I use Compass as a practical environment for learning how product decisions, risk-based testing, regression, automation and continuous integration fit together.

The current MVP stores its data locally in the browser.

**Technologies:** Next.js, TypeScript, Playwright and GitHub Actions.

## Testing foundations

| Area | Practical examples |
|---|---|
| Test design | [Boundary value analysis and equivalence partitioning](https://github.com/Zion8a/test-techniques-demo) |
| Java, JUnit and TDD | [Morse converter](https://github.com/Zion8a/testautomatisering-inlamningsuppgift-1-morse) |
| API testing | [Postman, Newman and CI](https://github.com/Zion8a/api-testing-newman-ci) |
| UI automation | [Playwright and cross-browser testing](https://github.com/Zion8a/playwright-ci-starter) |
| AI evaluation design | [AI Quality Lab](https://github.com/Zion8a/ai-quality-lab) |
| Earlier QA portfolio | [QA Career Journey](https://github.com/Zion8a/qa-career-journey-v2) |

I'm currently developing my skills in Java, JUnit, Selenium, Cucumber, Playwright, API testing, Git and continuous integration.

Alongside my studies, I also gain practical testing experience through crowdtesting assignments.

## How I work with AI

I use AI tools and coding agents to help explore problems, implement changes, generate test ideas and review technical work.

In my larger projects, my role includes defining scope, designing tests, making product decisions, investigating results and deciding which changes to accept. Coding agents have contributed to implementation, testing and documentation.

I try to distinguish between what a system claims, what the evidence supports and what still needs to be investigated.

## LIA — 2027

I'm looking for a LIA internship within software testing, Quality Engineering or test automation, preferably in the Stockholm area.

My planned internship period is **3 May – 17 December 2027**, with a summer break from 14 June to 15 August.

I'm especially interested in teams working with:

- Software quality and exploratory testing.
- Test automation and CI/CD.
- Product and risk-based Quality Engineering.
- AI-powered products and AI evaluation.

I'm looking for an environment where I can learn from experienced colleagues, contribute to meaningful quality work and continue developing my technical skills.

## Contact

**Johan Larsson**

Stockholm, Sweden

Email: [johan@bergochhav.nu](mailto:johan@bergochhav.nu)

I'm always interested in discussing software quality, test design, AI evaluation and the things our tests don't tell us.
