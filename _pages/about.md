---
layout: about
title: About
permalink: /
description: Machine Learning Security | Systems Security

profile:
  align: right
  image: prof_pic.jpg
  # address: >
  #   # <p>AS06-04-25</p>
  #   # <p>Singapore, 117416</p>

news: true  # includes a list of news items
selected_papers: false # includes a list of papers marked as "selected={true}"
social: true  # includes social icons at the bottom of the page
---

<!-- Write your biography here. Tell the world about yourself. Link to your favorite [subreddit](http://reddit.com){:target="\_blank"}. You can put a picture in, too. The code is already in, just name your picture `prof_pic.jpg` and put it in the `img/` folder. -->

##### Bio

Hi! I am a [Senior Researcher at Microsoft Research Cambridge](https://www.microsoft.com/en-us/research/people/aakolluri/). I study how systems security principles can help us build AI systems with rigorous guarantees. I am particularly interested in which costs of security are fundamental and which arise from the way we design computation. My research combines program analysis, probabilistic reasoning, algorithm design and systems building.

I currently investigate these questions in autonomous AI systems, where learned models increasingly decide what computations to perform. I completed my Ph.D. at NUS with [Prateek Saxena](https://www.comp.nus.edu.sg/~prateeks/) and my B.Tech. at IIT Kanpur.

<!-- [CV]({{ '/assets/pdf/CV.pdf' | relative_url }}) · [Google Scholar](https://scholar.google.com/citations?user=uNJfG-IAAAAJ&hl=en) · [GitHub](https://github.com/aashishkolluri) -->

##### Research

**Security architectures for autonomous AI systems.** How can we secure computations that learned models construct autonomously? In [FIDES](https://arxiv.org/abs/2505.23643) (NeurIPS 2026), we develop an information-flow control architecture that enforces security policies independently of the model's behavior. [SPIDES](https://arxiv.org/abs/2610.24277) and [Flowsh](https://arxiv.org/abs/2611.41839) extend this line of research to browser interactions and shell execution.

**Making security and distributed learning practical.** I study how redesigning computation can preserve useful capabilities under security and resource constraints. [PRUDENTIA](https://openreview.net/forum?id=g0aVCDY3gS) (ICLR 2026) improves agent autonomy without relaxing security policies. [LPGNet](https://dl.acm.org/doi/abs/10.1145/3548606.3560705) (CCS 2022), [PrivaCT](https://doi.org/10.1145/3460120.3484822) (CCS 2021) and our [per-user histograms](https://aashishkolluri.github.io/assets/pdf/papers/Per_user_topK.pdf) work develop mechanisms for useful learning and analytics with differential privacy. [CLUE-Mark](https://arxiv.org/abs/2411.11434) offers cryptographic guarantees for diffusion-model watermarking without modifying model parameters. [RETEXO](https://arxiv.org/abs/2302.13053) and my [Flower](https://github.com/adap/flower/pull/2428) contributions address the complementary challenge of efficient distributed learning.

**Understanding computational limits of security.** When do practical realizations of security mechanisms fail to deliver their theoretical guarantees? [HiDRA](https://arxiv.org/abs/2312.14461) (IEEE S&P 2024) exposes a computational barrier in deterministic Byzantine-robust aggregation. [RandEigen](https://arxiv.org/abs/2506.23183) (CCS 2025) uses randomization to overcome this barrier while retaining rigorous bias guarantees.

My broader work includes smart-contract security ([MAIAN](https://arxiv.org/abs/1802.06038), [EthRacer](https://arxiv.org/abs/1810.11605)), [blockchain consensus](https://www.comp.nus.edu.sg/~prateeks/papers/Invited-consensus.pdf), vulnerability localization ([VulnLoc](https://www.comp.nus.edu.sg/~prateeks/papers/VulnLoc.pdf), AsiaCCS 2021 Best Paper), program synthesis ([SynGuar](https://arxiv.org/abs/2106.11610)) and program translation ([DuoGlot](https://arxiv.org/abs/2301.11220)).

<!-- [More about my research]({{ '/research/' | relative_url }}) ·  -->
[All publications]({{ '/publications/' | relative_url }})


##### Research impact

At Microsoft Research, I work with product teams to translate our research into practical security mechanisms for AI agents. I initiated and led our engagement with GitHub, which contributed to experimental support for information-flow control in [GitHub Copilot CLI](https://commandline.microsoft.com/information-flow-control-moving-toward-secure-autonomous-agents/). Our research has also informed security mechanisms in [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/agents/security) and [Microsoft 365 Copilot](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/building-trust-aware-controls-for-ai-differentiated-handling-of-untrusted-conten/4562160).

My research on smart-contract security has also influenced industrial security practices. MAIAN analyzed nearly one million Ethereum smart contracts and identified previously unknown vulnerabilities at scale. Security firms including [Quantstamp](https://certificate.quantstamp.com/full/skale-network.pdf) and [ImmuneBytes](https://files.safe.de.fi/safe/files/audit/pdf/Lab_Astral_Audit_Report.pdf) have used MAIAN in commercial security audits. The tool has also been integrated into [SmartBugs](https://github.com/smartbugs/smartbugs) and is supported in [CertiK's version of the framework](https://github.com/CertiKProject/smartbugs-certik).

##### Academic service and recognition

I serve on the program committees of IEEE S&P (2026, 2027), ACM CCS (2026) and IEEE SaTML (2027). Our work on statistical vulnerability localization received the Best Paper Award at AsiaCCS 2021. I have also received the Flower Summer of Reproducibility Award and the NUS Research Scholarship.

I welcome conversations and collaborations on these research topics.


##### **Academic History & Internships**
<!-- ![](/assets/img/iitk.png)
*B.Tech (2013-17)* -->
<figure style="display:inline-block;">
<img src="/assets/img/microsoft.png" alt="drawing" width="50" />
<figcaption style="text-align:center;">Researcher (Feb'25-)</figcaption>
</figure>
<figure style="display:inline-block;">
<img src="/assets/img/bell_labs.png" alt="drawing" width="140" />
<figcaption style="text-align:center;">Intern (Jun-Aug'23)</figcaption>
</figure>
<figure style="display:inline-block;">
<img src="/assets/img/aqilliz.png" alt="drawing" width="120" />
<figcaption style="text-align:center;">Intern (Jun-Jul'20)</figcaption>
</figure>
<figure style="display:inline-block;">
<img src="/assets/img/nus_logo.jpeg" alt="drawing" width="120" />
<figcaption style="text-align:center;">Ph.D. (2018-24)</figcaption>
</figure>
<figure style="display:inline-block;">
<img src="/assets/img/nus_logo.jpeg" alt="drawing" width="120" />
<figcaption style="text-align:center;">Intern (Aug'17-May'18)</figcaption>
</figure>
<figure style="display:inline-block;">
<img src="/assets/img/flipkart.png" alt="drawing" width="120" />
<figcaption style="text-align:center;">Intern (May-Jul'16)</figcaption>
</figure>
<figure style="display:inline-block;">
<img src="/assets/img/iitk.png" alt="drawing" width="75" />
<figcaption style="text-align:center;">B.Tech. (2013-17)</figcaption>
</figure>