# Pavan Dev Singh Charak

[![npm: @parmana/verifier](https://img.shields.io/npm/v/@parmana/verifier?label=%40parmana%2Fverifier&color=cb3837)](https://www.npmjs.com/package/@parmana/verifier) [![PyPI: parmana-verifier](https://img.shields.io/pypi/v/parmana-verifier?label=parmana-verifier&color=3776ab)](https://pypi.org/project/parmana-verifier/)

Founder of [Parmana Systems](https://parmanasystems.com). I build two things for AI agents that act on real systems: control before each action runs, and evidence anyone can verify independently afterwards.

## About

I am a technology entrepreneur, AI systems builder and independent researcher. My work covers decision infrastructure, autonomous systems and verifiable computing, with a focus on how organisations keep control over actions taken by AI, software and people.

At Parmana Systems I am building deterministic authorisation, execution integrity and signed, independently verifiable evidence. The aim is to turn business intent into enforceable rules, so authorisation is explicit, execution is predictable and outcomes can be checked by someone who does not have to trust the system that produced them.

## Two themes

- **Pre-execution control.** Every action is checked against a policy a person has approved, right before it runs. Anything that doesn't match is stopped.
- **Post-execution evidence.** Each decision and result is recorded in a signed form that anyone can verify independently, offline, without relying on Parmana. Keeping this record is a regulatory requirement for many organisations.

> What can an AI agent do, and how do we prove it?
>
> A prompt instruction is not a control. What holds up is a check before each action that a person has approved, and a record a third party can verify without trusting the system that produced it.

## Open source

The core ([parmana-core](https://github.com/pavancharak/parmana-core)) and the [verifier](https://github.com/pavancharak/parmana-verifier) are open source under the Apache 2.0 licence.

## Security research

I reported two advisories in [AiSOC](https://github.com/beenuar/AiSOC), an open-source AI security operations platform: [GHSA-ghpm-vc6j-hp5r](https://github.com/beenuar/AiSOC/security/advisories/GHSA-ghpm-vc6j-hp5r) and [GHSA-hrc5-w9r3-2g8r](https://github.com/beenuar/AiSOC/security/advisories/GHSA-hrc5-w9r3-2g8r), both fixed in [PR #1750](https://github.com/beenuar/AiSOC/pull/1750). Listed in [AiSOC's credits](https://github.com/beenuar/AiSOC/blob/main/.github/CREDITS.md).

## Research

- [Why We Are Testing Whether Our Tests Can Be Trusted](https://github.com/pavancharak/parmana-core/blob/main/docs/essays/why-we-are-testing-whether-our-tests-can-be-trusted.md) (essay, November 2026). If a system claims unauthorised actions cannot execute, we must test whether our tests would detect the mechanisms that make that claim false. Draws on mutation testing of Parmana's cryptographic core.
- [The Infrastructure Dependency Gap](https://github.com/pavancharak/parmana-core/blob/main/research/infrastructure-dependency-gap.pdf) (position paper, November 2026). Autonomous AI systems must keep business authority and execution accountability when infrastructure fails. Experimental validation is pending.
- [The Authority Gap: Why Autonomous AI Needs Deterministic Execution Boundaries](https://github.com/pavancharak/parmana-core/blob/main/authority-gap.md) (discussion draft, November 2026). An institution's authority over an AI agent must be declared independently, decided deterministically and enforced at execution, with evidence kept verifiable.
- [Beyond Trust But Verify: Why Autonomous AI Needs Verifiable Execution](https://github.com/pavancharak/parmana-core/blob/main/docs/research-papers/beyond-trust-but-verify.md) (research paper, November 2026). Authority over autonomous AI must be explicit, independently evaluated and verifiable.
- [From Machine-Readable Policy to Enforced Authority](https://github.com/pavancharak/parmana-core/blob/main/research/from-machine-readable-policy-to-enforced-authority.pdf) (research paper, November 2026). A reference architecture that separates AI-generated intent from institutional authority, evaluates authorisation independently of the agent, enforces it at the execution gateway and records verifiable evidence.

**Published work on Parmana**

- [Parmana research paper (PDF)](docs/parmana-paper.pdf): the design of Parmana and its approach to verifiable agent authorisation.
- [Regulation mapping](https://docs.parmanasystems.com/security/regulation-mapping): how Parmana supports human oversight and record keeping under the EU AI Act, NIST AI RMF, ISO/IEC 42001 and RBI guidance.
- [OWASP mapping](https://docs.parmanasystems.com/security/owasp-mapping): how Parmana addresses the OWASP Top 10 for LLM and Agentic Applications.
- [How Parmana compares](https://docs.parmanasystems.com/how-parmana-compares): Parmana set against IAM, API gateways and LLM guardrails, including where it is weaker.
- [Mutation testing results](https://github.com/pavancharak/parmana-core/blob/main/docs/internal/testing/MUTATION-TESTING.md): how well the tests in parmana-core's security-critical packages catch deliberate changes, with the surviving changes reviewed.

## Services and speaking

- **Advisory:** product strategy, roadmap and go-to-market for AI platforms and regulated products.
- **Architecture and design reviews:** implementation support for teams building AI systems that act on money or records.
- **Research collaboration:** verifiable AI, agent authorisation, governance and audit evidence.
- **Speaking:** conferences, panels, webinars and workshops on AI governance and trust, for business leaders, boards, regulators and students.

**Typical audiences:** business leaders deciding what AI agents may do with money, customers and systems of record; security teams that authorise, monitor and audit agent actions; governance and compliance teams that must show evidence to regulators; and educators shaping AI policy.

**[Book a call](https://cal.com/pavan-charak/)** to talk through one real problem.

## Experience

- **Founder and Product Lead, [Parmana Systems](https://parmanasystems.com)** (August 2023 to present): built the authorisation and enforcement layer for AI agents, from 0 to 1 as sole builder, covering problem definition, architecture and implementation.
- **Product Manager, Bada Business** (February to July 2023): launched 0-to-1 products for digital learning and business education.
- **Associate Product Manager, Shaadi.com** (October 2021 to January 2023): onboarding, activation and trust and safety for a platform with more than 2 million monthly active users.
- **Associate Product Manager, MakeMyTrip** (April 2018 to March 2020): marketplace and supply-side products across hotels.
- **Account Manager, MakeMyTrip** (April 2016 to March 2018): strategic partnerships for a hospitality portfolio above ₹1,500 crore a year.
- **Founder, 132Connect** (April 2015 to March 2016): a platform connecting engineering students with jobs.
- **Software Engineer, Tata Consultancy Services** (March 2010 to April 2013).

## Education

- MBA in Finance, IMT Ghaziabad
- B.Tech, NIT Srinagar

## Team

- **Mohinder Singh Charak**, Co-Founder and Director. Indian Army veteran with 30 years of service.
- **K. Venkata Abhigna**, Partnership Manager. Works on AI automation for high-precision industries, building zero-error workflows for manufacturing, aerospace, defence and medical devices.

## Contact

- Consulting, speaking and partnerships: founder@parmanasystems.com
- LinkedIn: [linkedin.com/in/pavancharak](https://www.linkedin.com/in/pavancharak/)
- Website: [parmanasystems.com](https://parmanasystems.com)
- Calendar: [cal.com/pavan-charak](https://cal.com/pavan-charak/)
