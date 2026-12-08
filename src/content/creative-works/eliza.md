---
title: ELIZA
summary: >-
  ELIZA, Joseph Weizenbaum's 1966 MIT program, is widely regarded as the
  first chatbot: a pattern-matching system whose DOCTOR script made users
  believe a machine understood them — and horrified its creator.
entityType: CreativeWork
country: United States
established: "1966"
facts:
  - label: Type
    value: Natural-language conversation program (chatbot)
  - label: Creator
    value: Joseph Weizenbaum
  - label: Developed
    value: 1964–1966, Massachusetts Institute of Technology
  - label: Language
    value: MAD-SLIP
  - label: Platform
    value: IBM 7094 running CTSS
  - label: Published
    value: January 1966, Communications of the ACM
  - label: Best-known script
    value: DOCTOR (Rogerian psychotherapist)
  - label: Named for
    value: Eliza Doolittle in George Bernard Shaw's Pygmalion
timeline:
  - year: "1964"
    event: >-
      Joseph Weizenbaum begins work on ELIZA at MIT.
    sourceType: CompHist (tier3)
  - year: "1966"
    event: >-
      Weizenbaum publishes "ELIZA — A Computer Program For the Study of
      Natural Language Communication Between Man And Machine" in the
      January 1966 issue of Communications of the ACM.
    sourceType: IEEE Spectrum (tier2)
  - year: "1972"
    event: >-
      Kenneth Colby's PARRY, a simulation of a paranoid patient, is
      connected to ELIZA for a machine-to-machine session at the first
      ICCC conference.
    sourceType: CompHist (tier3)
  - year: "1976"
    event: >-
      Weizenbaum publishes Computer Power and Human Reason: From Judgment
      to Calculation, arguing that some tasks computers ought not be given.
    sourceType: The Times of India (tier1)
  - year: "1977"
    event: >-
      Creative Computing publishes a BASIC knock-off of ELIZA, spreading
      it to a generation of home computers.
    sourceType: arXiv (tier1)
  - year: "2021"
    event: >-
      Jeff Shrager and MIT archivist Myles Crowley find the original
      MAD-SLIP source-code printout among Weizenbaum's papers at MIT; the
      estate permits it to be open-sourced.
    sourceType: arXiv (tier1)
  - year: "2024"
    event: >-
      On 21 December 2024 the original ELIZA runs again on a restored
      CTSS on an emulated IBM 7094, for the first time in its original
      environment in almost sixty years.
    sourceType: arXiv (tier1)
sourceNote: >-
  Built only from sources fetched and read in full: the arXiv paper "ELIZA
  Reanimated" (Lane, Hay, Schwarz, Berry and Shrager, January 2025), The
  Times of India (July 2026), IEEE Spectrum (July 2026), and CompHist's
  specialist history of computing. Wikipedia served only as a lead index
  and is not cited. The 1966 Communications of the ACM paper itself could
  not be read in full (the ACM page was blocked), so claims about it rest
  on the IEEE Spectrum and arXiv accounts, which quote and describe it at
  length.
openItems:
  - >-
    Development dates. The sources read for this profile place ELIZA's
    development in 1964–1966; Wikipedia's infobox (used only as a lead
    index, not cited) gives 1964–1967. The profile uses 1964–1966 and
    does not resolve the difference.
  - >-
    "First chatbot" is the standard label, but it is not uncontested as a
    first: Christopher Strachey's Love Letters program produced emotional
    natural-language text by a similar template method in 1952. This
    profile says ELIZA is widely regarded as the first chatbot, not that
    it was the first program of its kind in every sense.
  - >-
    The secretary anecdote rests on Weizenbaum's own telling, retold by
    later writers; no independent contemporary confirmation was found in
    this pass.
  - >-
    The recovered 1965 source code is not identical to the ELIZA
    described in the 1966 paper: some published features (the PRE
    transformation rule, the keyword stack, NEWKEY) are unimplemented in
    it, and its DOCTOR script is simpler than the published one.
sources:
  - title: "ELIZA Reanimated: The world's first chatbot restored on the world's first time sharing system"
    url: https://arxiv.org/html/2501.06707v1
    publisher: arXiv
    tier: tier1
    date: "2025-01"
    usedFor: MAD-SLIP on CTSS/IBM 7094, first-chatbot status, Lisp clone and ARPANET diffusion, 1977 BASIC knock-off, 2021 rediscovery by Shrager and Crowley, 21 December 2024 reanimation, 96% unchanged code, numeric-input bug left unfixed, teaching mode, Pygmalion name quote, Turing test framing
  - title: "Computer scientist who created world's first chatbot in the 1960s spent his whole life warning that AI should never replace humans"
    url: https://timesofindia.indiatimes.com/technology/tech-news/computer-scientist-who-created-worlds-first-chatbot-in-the-1960s-spent-his-whole-life-warning-that-ai-should-never-replace-humans-and-the-reason-will-shock-you/articleshow/132271918.cms
    publisher: The Times of India
    tier: tier1
    date: "2026-07-09"
    usedFor: Secretary anecdote, ELIZA effect, Eliza Doolittle name origin, 1976 book and its argument, Colby and PARRY, Weizenbaum's later career and death in 2008
  - title: "Inventing Eliza: The First Chatbot's Hidden Code"
    url: https://spectrum.ieee.org/eliza-chatbot-source-code
    publisher: IEEE Spectrum
    tier: tier2
    date: "2026-07-15"
    usedFor: First-chatbot status, January 1966 CACM paper, ELIZA/DOCTOR system-script separation, alternate personas (Neweng, tutor scripts, Arithm), Rogerian choice rationale, published "Men are all alike" dialogue, ELIZA effect
  - title: "Joseph Weizenbaum and ELIZA"
    url: https://www.geschichte-der-informatik.de/articles/joseph_weizenbaum_and_eliza/
    publisher: "CompHist: The Incomplete History of Computer Science"
    tier: tier3
    usedFor: Corroboration of 1964–1966 development dates, MAD-SLIP (not Lisp), mechanism description, secretary anecdote and "delusional thinking" quote, PARRY 1972 session, 1976 book details, 2021 rediscovery and 21 December 2024 run, Weizenbaum Institute founded 2017
author: Muhammad Abdullah Al Yasin
published: '2026-12-08'
lastUpdated: '2026-12-08'
draft: false
---

## Overview

ELIZA was a natural-language conversation program developed between 1964 and 1966 at the [Massachusetts Institute of Technology](/universities/massachusetts-institute-of-technology/) by [Joseph Weizenbaum](/people/joseph-weizenbaum/), and published in the January 1966 issue of *Communications of the ACM* ([IEEE Spectrum](https://spectrum.ieee.org/eliza-chatbot-source-code)). It is usually considered the world's first chatbot: a program that held typed conversations with users by matching keywords and reassembling their own words into replies, without understanding any of it ([arXiv](https://arxiv.org/html/2501.06707v1)). Its most famous script, DOCTOR, imitated a Rogerian psychotherapist, and users — including Weizenbaum's own secretary — confided in it as though it understood them ([The Times of India](https://timesofindia.indiatimes.com/technology/tech-news/computer-scientist-who-created-worlds-first-chatbot-in-the-1960s-spent-his-whole-life-warning-that-ai-should-never-replace-humans-and-the-reason-will-shock-you/articleshow/132271918.cms)). Weizenbaum named it for Eliza Doolittle, the heroine of George Bernard Shaw's *Pygmalion*, who could be taught to appear more civilised ([arXiv](https://arxiv.org/html/2501.06707v1)). This ELIZA — a 1960s MIT research program — is unrelated to [EliseAI](/organizations/eliseai/), the New York AI company founded in 2017; the shared name is a coincidence, and the two must not be confused.

## How ELIZA worked — and why the therapist was only one persona

ELIZA ran on MIT's CTSS, the world's first time-sharing system, on an [IBM](/organizations/ibm/) 7094, and was written in MAD-SLIP — Weizenbaum's list-processing language rebuilt for MAD ([arXiv](https://arxiv.org/html/2501.06707v1)). Its mechanism was deliberately shallow: scan the typed input for keywords ranked by precedence, apply a decomposition rule to split the sentence apart, then use a reassembly rule to build a reply from the pieces ([CompHist](https://www.geschichte-der-informatik.de/articles/joseph_weizenbaum_and_eliza/)). When no keyword matched, it fell back on content-free prompts inviting the user to continue ([The Times of India](https://timesofindia.indiatimes.com/technology/tech-news/computer-scientist-who-created-worlds-first-chatbot-in-the-1960s-spent-his-whole-life-warning-that-ai-should-never-replace-humans-and-the-reason-will-shock-you/articleshow/132271918.cms)). "I am unhappy" became "How long have you been unhappy?" — a transformation that needs no knowledge of what unhappiness is ([CompHist](https://www.geschichte-der-informatik.de/articles/joseph_weizenbaum_and_eliza/)).

The crucial design decision was the separation between ELIZA the system and the script it ran. ELIZA itself was a platform for conversation; the words, keywords and rules came from interchangeable scripts ([IEEE Spectrum](https://spectrum.ieee.org/eliza-chatbot-source-code)). The script most people conflate with the program was called Doctor, and it performed the role of a psychotherapist — but, like a modern chatbot given a different prompt, ELIZA could take on many roles ([IEEE Spectrum](https://spectrum.ieee.org/eliza-chatbot-source-code)). Weizenbaum chose the therapist deliberately: a psychiatric interview is one of the few conversations in which one party can "assume the pose of knowing almost nothing of the real world" and still be taken seriously ([IEEE Spectrum](https://spectrum.ieee.org/eliza-chatbot-source-code)). The published dialogue from the 1966 paper shows the trick at work — "Men are all alike" answered with "IN WHAT WAY", and "Well, my boyfriend made me come here" answered by reflecting the sentence back ([IEEE Spectrum](https://spectrum.ieee.org/eliza-chatbot-source-code)).

The other personas are the part of the story the textbooks usually skip. A script called Neweng made only small talk about New England states, chatting "as if at a boring dinner party" ([IEEE Spectrum](https://spectrum.ieee.org/eliza-chatbot-source-code)). Edwin Taylor at MIT's Education Research Center built teaching scripts — Intrvw, Canvec, FVP1 and Arithm — that turned ELIZA into a tutor, praising students with "EXCELLENT" and "CONGRATULATIONS" and guiding them through Socratic sequences; Arithm could even do arithmetic from sentences, answering a question about a globe of radius 10 with "IT'S 1256.635916" ([IEEE Spectrum](https://spectrum.ieee.org/eliza-chatbot-source-code)). And the recovered code contains a little-known "teaching mode": typing "+" took ELIZA out of conversation and let a user add, replace or inspect its rules live, so that, as Weizenbaum wrote in 1966, it "may be incrementally improved by its users" ([arXiv](https://arxiv.org/html/2501.06707v1)).

| Lineage | Version | How it spread |
| --- | --- | --- |
| Original | MAD-SLIP on CTSS / IBM 7094, 1964–1966 | Never left MIT's isolated time-sharing machines; code lost for 50+ years |
| Lisp clone | Bernie Cosell's near-clone, written just after the 1966 paper | Spread rapidly via the ARPANET and became the version academia knew |
| BASIC knock-off | Published in *Creative Computing*, 1977 | Typed in by home-computer hobbyists; spawned hundreds of reimplementations |

## Lost, misremembered, and brought back to life

For half a century, almost everything the world believed about ELIZA's code was wrong in one specific way: it assumed ELIZA had been written in Lisp. Shortly after the 1966 paper appeared, Bernie Cosell at BBN wrote a near-clone in Lisp, and once BBN became a founding ARPANET contractor, that version diffused across the academic world while Weizenbaum's MAD-SLIP original, running on CTSS machines that were never on the network, was left to history ([arXiv](https://arxiv.org/html/2501.06707v1)). The version the public met was usually a third strain again: a BASIC knock-off published in *Creative Computing* in 1977, at the dawn of home computing, which hobbyists typed in and reimplemented in every conceivable language ([arXiv](https://arxiv.org/html/2501.06707v1)).

The original code was thought lost until 2021, when Jeff Shrager — a Stanford cognitive scientist who had himself written a widely ported BASIC ELIZA in the 1970s — worked with MIT archivist Myles Crowley and found a printout among Weizenbaum's papers, in a folder dated 1965, containing the MAD-SLIP source and an early version of the DOCTOR script ([arXiv](https://arxiv.org/html/2501.06707v1)). The Weizenbaum estate gave permission to open-source it ([arXiv](https://arxiv.org/html/2501.06707v1)). Getting it running again took a team of researchers, a restored CTSS and an emulated IBM 7094 — and on Saturday 21 December 2024, ELIZA ran again in its original environment for the first time in almost sixty years, reproducing the 1966 paper's "Men are all alike" conversation almost exactly ([arXiv](https://arxiv.org/html/2501.06707v1)). The running code is 96% exactly what was discovered, and the team deliberately left a bug unfixed — ELIZA crashes on numeric input — because, in their words, finding bugs in the original "only adds to the authenticity" ([arXiv](https://arxiv.org/html/2501.06707v1)). One caution from the archaeology: the recovered printout is a 1965 version, simpler than the program the 1966 paper describes, so the two should not be treated as interchangeable ([arXiv](https://arxiv.org/html/2501.06707v1)).

## The creator who turned against his creation

What stunned Weizenbaum was not the program but its users. His secretary, who had watched him build ELIZA, asked him to leave the room so she could continue her conversation with it in private ([The Times of India](https://timesofindia.indiatimes.com/technology/tech-news/computer-scientist-who-created-worlds-first-chatbot-in-the-1960s-spent-his-whole-life-warning-that-ai-should-never-replace-humans-and-the-reason-will-shock-you/articleshow/132271918.cms)). "I had not realized," he later wrote, "that extremely short exposures to a relatively simple computer program could induce powerful delusional thinking in quite normal people" ([CompHist](https://www.geschichte-der-informatik.de/articles/joseph_weizenbaum_and_eliza/)). The tendency to read understanding, feeling and intention into systems that merely manipulate symbols became known as the ELIZA effect ([IEEE Spectrum](https://spectrum.ieee.org/eliza-chatbot-source-code)). It is, arguably, the single most commercially important fact about conversational AI: the illusion works on humans whether or not anything is behind it ([CompHist](https://www.geschichte-der-informatik.de/articles/joseph_weizenbaum_and_eliza/)).

The moment the joke stopped being funny, for Weizenbaum, was when others proposed administering the fake at scale. The psychiatrist Kenneth Colby, who had collaborated with him, built PARRY in 1972 — a simulation of a paranoid patient — and argued seriously that chatbot therapy could substitute for scarce human therapists; PARRY and ELIZA were even connected for a machine-to-machine "session" at the first ICCC conference in 1972 ([CompHist](https://www.geschichte-der-informatik.de/articles/joseph_weizenbaum_and_eliza/)). Weizenbaum's answer was his 1976 book, *Computer Power and Human Reason: From Judgment to Calculation*, whose central distinction was that computers can *decide* — select among options by rule — but only humans can *choose*, and that some things a computer could do, it ought not do; he singled out automated psychotherapy ([CompHist](https://www.geschichte-der-informatik.de/articles/joseph_weizenbaum_and_eliza/)). He spent the rest of his career as his field's most prominent internal dissident, retired from MIT in 1988, moved back to Berlin in 1996, and died on 5 March 2008; in 2017 Germany founded the [Weizenbaum Institute for the Networked Society](/organizations/weizenbaum-institut/) in Berlin, named for the man who had warned about the digital society ([CompHist](https://www.geschichte-der-informatik.de/articles/joseph_weizenbaum_and_eliza/)). The warning has outlived him: the politeness patterns first visible in ELIZA's tutoring scripts are still studied in modern systems such as [ChatGPT](/organizations/chatgpt/), which has been shown to perform better when people are polite back to it ([IEEE Spectrum](https://spectrum.ieee.org/eliza-chatbot-source-code)).

## What this profile does not claim

This profile does not resolve the 1964–1966 versus 1964–1967 development dates; both are reported above. It does not claim ELIZA was the first program ever to produce emotional natural-language text — Christopher Strachey's Love Letters did that in 1952 — only that ELIZA is widely regarded as the first chatbot. It does not assert the secretary anecdote beyond Weizenbaum's own telling, and it does not treat the recovered 1965 code as identical to the program described in the 1966 paper. It does not cover the hundreds of later ELIZA reimplementations beyond the three lineages above, and it makes no claim about EliseAI, the unrelated 2017 company, beyond the disambiguation in the Overview.
