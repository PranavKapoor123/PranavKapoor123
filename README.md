![Pranav Kapoor — UC Davis Computer Science, June 2027 — Applied AI, data analytics and software engineering](header.svg)

[![LinkedIn](LinkedIn.svg)](https://www.linkedin.com/in/pranav-kapoor2006/) 

**Open to full-time U.S. roles starting in 2027.** I build software that helps people check what a model missed, from small patches of building damage to conflicting details in a document.

![Python](Python.svg) ![SQL](SQL.svg) ![PyTorch](PyTorch.svg) ![FastAPI](FastAPI.svg) ![Docker](Docker.svg) ![Git](Git.svg) ![Godot](Godot.svg)

## Selected projects

### [Assessing disaster damage from satellite images](https://github.com/Parnita-C/Building-Damage-Assessment-from-Satellite-Imagery)

`Python` `PyTorch` `Computer vision` `Model evaluation`

Our team compared two models on the xBD dataset. I set up the GPU environment and ran the final evaluation on **933 held-out pairs** of pre- and post-disaster images.

| Metric | SegFormer | CNN U-Net |
| --- | ---: | ---: |
| Overall pixel accuracy | 95.4% | **97.2%** |
| Mean IoU across five classes | **45.5%** | 44.0% |
| Minor damage IoU | **17.5%** | 1.6% |

Background accounted for most pixels. Measuring how closely each model’s predictions overlapped the labeled areas (IoU) revealed a different winner for minor damage. Both models still struggled with that class.

### [Antsy Airlines](https://github.com/Antsy-Airlines/AntsyAirlinesGodot)

`Godot` `Level design` `Gameplay testing`

In this cooperative game, two to four players load cargo and manage a flight. I prototyped the route from the airport cargo area into the aircraft cabin and helped build the cutscene system.

During playtesting, I spotted interaction prompts that stayed visible during takeoff. I also ran **36 automated checks** on our test branch. All 3 game-loop, 19 cargo and 14 takeoff checks passed.

[View my contributions and test results →](https://github.com/Antsy-Airlines/AntsyAirlinesGodot/blob/main/docs/contributions/pranav-kapoor.md)

## Document intelligence

During my data analytics internship, I worked on three tools that help reviewers trace a finding back to its source.

**RegulaMosaic · Policy comparison**  
I built a tool that compared internal policies against 55 regulatory directives. It returned the correct source page in **62 of 62 internal citation tests**.

**KYC Sentinel · Document verification**  
I built a workflow that extracts fields from PDFs and scans, compares details across documents and flags conflicts for a reviewer to resolve.

**Auralytix · Audit analytics**  
I helped the team translate audit requirements into testable checks and link dashboard findings to supporting excerpts.

## More experience

**AISquare Studio · Co-Creator Intern**

I test Math Premier League from sign-in through final scores, reproduce discrepancies between multiplayer sessions and leaderboards, and verify fixes with developers.

**Finesse Global · Data Analytics Intern**

I used Python and Alteryx to prepare insurance data and evaluated a 300-tree Random Forest on a held-out test set.

**Goltens Worldwide · Cybersecurity Intern**

I supported network monitoring, reviewed access controls with the IT team and documented incidents for follow-up.

**Certifications** · Microsoft Certified: Azure Fundamentals · Alteryx Designer Core
