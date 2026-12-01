---
layout: about
title: About
permalink: /
subtitle: Ph.D. Candidate in Computer Science, <a href='https://www.cs.fsu.edu/'>Florida State University</a>. Advised by <a href='https://guangwang.me/'>Prof. Guang Wang</a>.

profile:
  align: right
  image: prof_pic.jpg
  image_alt: Portrait of Dahai Yu # without this, the alt text is the file name
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Dept. of Computer Science</p>
    <p>Florida State University</p>
    <p>Tallahassee, FL 32306, USA</p>
    <p><a href="mailto:dahai.yu@fsu.edu">dahai.yu@fsu.edu</a></p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: false # icons live in the navbar instead (see enable_navbar_social)

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder
---

I am a Computer Science Ph.D. candidate at **Florida State University**, advised by [Prof. Guang Wang](https://guangwang.me/). Before coming to FSU, I received my B.S. in Big Data Management and Application from the **Department of Information Management, Peking University**, where I worked with Prof. Bolin Hua on text mining for scientific literature.

My research builds **trustworthy machine learning systems for the physical world**. Concretely, I work on uncertainty quantification for spatiotemporal prediction, generative models for mobility and energy data, and decision-making pipelines that stay reliable when the downstream stakes are high — energy demand, healthcare access, and post-disaster power restoration.

Recurring threads in my work:

- **Uncertainty-aware spatiotemporal prediction.** Graph neural networks and selective state space models that report calibrated uncertainty alongside their point predictions ([UQGNN](/publications/#yu2025uqgnn), [TrustEnergy](/publications/#yu2026trustenergy), [HealthMamba](/publications/#yu2026healthmamba), [EnergyMamba](/publications/#yu2026energymamba)).
- **Generative models for mobility, energy, and health.** My coauthors and I model mobility and human activity traces ([MobiDiff](/publications/#xu2026mobidiff), [SynHAT](/publications/#xu2026synhat), [ZeroHAT](/publications/#xu2026zerohat)), generate energy and time-series data ([SynEnergy](/publications/#jiang2026synenergy), [E4GEN](/publications/#jiang2026e4gen)), and impute missing utility readings ([MBDiff](/publications/#xu2026mbdiff)). For longitudinal health records, [SynEHR](/publications/#li2026synehr) uses a language model to generate clinical visits over time.
- **Uncertainty quantification for LLM reasoning.** [SymboUQ](/publications/#yu2026symbouq), accepted to the AAAI 2027 Main Technical Track, uses symbolic verification to assess spatial reasoning.
- **From prediction to decisions.** Predict-then-optimize pipelines where the uncertainty estimate actually changes the allocation — e.g. [equitable post-disaster power restoration](/publications/#jiang2025epopr) — and the measurement that tells planners where to act, such as [healthcare accessibility and resilience in the rural Florida Panhandle](/publications/#yu2026ruralhealth).

My work has appeared at NeurIPS, AAAI, IJCAI, ACM SIGKDD, ACM SIGSPATIAL, ACM CIKM, ACM IMWUT (UbiComp), and SIAM SDM. I received the **Dean's Award for Doctoral Excellence** from Florida State University in 2026, and the **Challenge Cup Second Prize** and a **Third Prize Scholarship** at Peking University. I am always happy to talk about spatiotemporal foundation models, calibration, or urban data — feel free to reach out.
