---
theme: ./slidev-theme-aalto-scicomp
themeConfig:
  palette: aalto-classic
  titles: aalto
  credit:
    text: Enrico Glerean · CC BY 4.0
    url: https://eglerean.github.io/
  download:
    url: /Glerean_2026_ResearchEthicsIntegrityCompliance.pdf
    text: Download PDF
favicon: https://eglerean.github.io/favicon.svg
title: Research Ethics, Integrity, Compliance
author: Enrico Glerean
info: |
  Slides by Enrico Glerean (https://eglerean.github.io/), CC BY 4.0.
  Course: Research Ethics for Doctoral Students
  Source: https://github.com/eglerean/eth-int-comp
keywords: research ethics, research integrity, research compliance, medical imaging, AI, incidental findings, data leakage, Enrico Glerean, https://eglerean.github.io/
layout: cover
color: dark
class: no-footer
hexText: "ETHICS\nINTEGRITY\nCOMPLIANCE"
hexSeed: 7
---
###### Research Ethics for Doctoral Students

# Research Ethics, Integrity, Compliance

::presenter::
**Dr. Enrico Glerean**, Staff Scientist, Aalto University

<div class="license-line"><CcBy /> <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener">CC BY 4.0</a> · <a href="https://github.com/eglerean/eth-int-comp" target="_blank" rel="noopener" class="gh-link" title="Slides on GitHub" aria-label="Slides on GitHub"><carbon-logo-github class="gh-icon" /> GitHub</a> · <a href="https://eglerean.github.io/eth-int-comp/Glerean_2026_ResearchEthicsIntegrityCompliance.pdf" target="_blank" rel="noopener" class="gh-link" title="Slides as PDF" aria-label="Slides as PDF"><carbon-document-pdf class="gh-icon" /> PDF</a></div>

<style>
h1 { font-size: 2.5rem !important; line-height: 1.1 !important; }
/* Red eyebrow on the black cover, same red as the eyebrows on the other slides */
h6, h6:not(.opacity-100) { color: #E8413E !important; }
p { font-size: 0.95rem; }
.cover-presenter p { font-size: 0.85rem; }
.license-line { margin-top: 0.45rem; font-size: 0.75rem; white-space: nowrap; }
.gh-icon { vertical-align: -0.2em; width: 1.15em; height: 1.15em; }
.license-line a.gh-link { border-bottom: none; text-decoration: none; color: inherit; }
</style>

---
layout: image-right
image: /book-secure-ai-personal-data.png
class: fit-image
title: "About me"
---

###### About me

# Enrico Glerean, DSc.

**Staff scientist and Data Agent** at Aalto University. My research background is in **neuroimaging**: fMRI, brain connectivity, and longitudinal brain and behaviour studies ([Google Scholar](https://scholar.google.com/citations?user=sD90SmMAAAAJ)). I train and support researchers with **handling personal data** (anonymization, secure computing), medical images, clinical trials, **research ethics and research integrity** (AI and new technologies), statistics, and **open science**. I coordinate **LUMI AI Factory trainings** at Aalto University.

**Other affiliations / COI**

- [CodeRefinery](https://coderefinery.org/): Nordic network to teach computational reproducibility
- [Finnish Reproducibility Network](https://www.finnish-rn.org/): national network to raise awareness of reproducibility
- [Support Pool of Experts](https://www.edpb.europa.eu/support-pool-of-experts-spe-programme_en) at the European Data Protection Board: open training materials on personal data, AI and cybersecurity
- Member of the [EU AI Act Advisory Forum](https://digital-strategy.ec.europa.eu/en/policies/ai-advisory-forum)
- Teacher in the [Data Steward training programme](https://www.tuni.fi/en/study-with-us/data-steward), Tampere University

<div class="bio-refs">
<strong>References</strong>
<ol>
<li>Book: <a href="https://www.edpb.europa.eu/documents/support-pool-of-experts/fundamentals-of-secure-ai-systems-with-personal-data_en">Fundamentals of Secure AI Systems with Personal Data</a> (EDPB, 2025)</li>
<li>Slides: <a href="https://github.com/eglerean/genAI_researchintegrity">Generative AI tools and research integrity</a></li>
<li>Slides: <a href="https://eglerean.github.io/posts/nordic-data-stewardship-seminar-2026/">Responsible AI in research: ethics, integrity, compliance</a> (Nordic Data Stewardship Network, 2026)</li>
<li>Slides: <a href="https://zenodo.org/records/18609058">Data available on unreasonable request</a> (Zenodo, 2026)</li>
<li>Slides: <a href="https://eglerean.github.io/posts/fpf-talk/">Talk at the Future of Privacy Forum</a></li>
</ol>
</div>

<style>
.slidev-layout h1 { font-size: 1.8rem !important; margin-bottom: 0.5rem !important; }
.slidev-layout p, .slidev-layout li { font-size: 0.74rem !important; line-height: 1.35 !important; }
.slidev-layout p { margin: 0.4rem 0 !important; }
.slidev-layout ul { margin-top: 0.1rem !important; }
.slidev-layout li { margin: 0.05rem 0 !important; }
.slidev-layout .bio-refs { margin-top: 0.5rem; font-size: 0.64rem; line-height: 1.3; }
.slidev-layout .bio-refs ol { margin: 0.1rem 0 0 1.1rem !important; padding: 0 !important; list-style: decimal; }
.slidev-layout .bio-refs li { font-size: 0.64rem !important; line-height: 1.3 !important; margin: 0 !important; }
</style>

---
layout: end
color: clay
class: question
hexSeed: 11
title: "Opening discussion 1: How do you know that your research is ethical?"
---

###### Opening discussion · 1 of 3

# How do you know that your research is ethical?

Think about your own doctoral research.

<!--
Timing: 2–3 minutes. Start without definitions. Give 30 seconds to reflect; take 3–4 responses. Ask for a one-sentence description of their research only if needed. Record key words, not full responses. Do not reveal the frameworks yet.

**Possible answers: why my research is ethically justified**

- Scientific value: addresses a meaningful question or gap in knowledge.
- Societal value: may improve understanding, diagnosis, prognosis or treatment of brain disease (including long-term or indirect benefits).
- Benefits are proportionate to risks, burdens and costs; unnecessary harm is avoided.
- Participants are treated with dignity, respect and autonomy; participation is voluntary, with appropriate information and consent.
- People with cognitive impairment or other vulnerabilities receive appropriate safeguards; recruitment avoids coercion.
- Fair recruitment and inclusion; benefits and burdens are distributed fairly; unjustified exclusions are avoided.
- Privacy and confidentiality are protected; only necessary personal data are collected and access is controlled.
- The research question, methods, sample size and analysis are scientifically justified; researchers have the necessary competence.
- Potential harms to participants, patient groups, future patients, society and the environment have been considered.
- Research results are reported honestly, transparently and responsibly, without exaggerated claims.
- Ethics review or approval has been obtained where required; conditions are followed.
- Applicable laws, data protection requirements, research permits, data-use agreements and institutional rules are respected.
- Conflicts of interest are disclosed and managed; independence of research is protected.
- Resources, public funding, participant time and computing infrastructure are used responsibly.
- The supervisor, research team and institution provide appropriate oversight and support; concerns are revisited as the project changes.

**If students say "it was approved" or "it is legal"**

Ask: Is approval enough if a foreseeable problem emerges later?

Ethics review, legal compliance and ethical justification are related but not interchangeable. Not every project requires prior ethics review.
-->

---
layout: end
color: sand
class: question aalto-red
hexSeed: 12
title: "Opening discussion 2: Unethical behaviour by a researcher"
---

###### Opening discussion · 2 of 3

# What would you consider unethical behaviour by a researcher in your field?

Think of practices, not of people you know.

<!--
Timing: 2–3 minutes. Collect a few short answers; do not ask students to name colleagues or disclose misconduct. Use the harm prompt only if needed.

**Possible answers: misconduct and questionable research practices**

- Fabrication: inventing data, patients, scans, observations or results.
- Falsification: manipulating images, labels, measurements or results to misrepresent findings.
- Plagiarism: using others' text, ideas, code, figures or results without proper attribution.
- Cherry-picking results, selective reporting, suppressing negative findings or excluding inconvenient subjects without justification.
- P-hacking, undisclosed multiple testing, HARKing (presenting post-hoc hypotheses as a priori) or unjustified analytical flexibility.
- Knowingly using invalid methods, data leakage, inappropriate validation or ignoring known confounders.
- Overstating diagnostic accuracy, generalisability, clinical readiness or causal conclusions; hiding uncertainty and limitations.
- Inadequate documentation, withholding information needed for verification, or irresponsible use of AI-generated code, claims or references.
- Gift, ghost or honorary authorship; unfair allocation of credit; appropriating a junior researcher's work.
- Poor supervision, bullying, coercion, discrimination, retaliation or pressuring others to produce positive results.
- Undisclosed conflicts of interest, commercial pressure or misuse of confidential peer-review material.
- Misusing research data, sharing identifiable scans without authorisation, bypassing required approvals or using data beyond permitted purposes.
- Ignoring known errors, failing to correct published findings, or wasting participant time and research resources.

**Verbal follow-up:** "What if the research is conducted correctly and is scientifically successful? Could it still cause harm?"

- Physical burden, discomfort, anxiety or incidental findings in research MRI.
- Privacy breaches or re-identification of imaging, genomic or linked clinical data.
- Stigmatisation of patient groups or misleading claims about brain-based characteristics.
- Biased models or unequal diagnostic performance across ages, sexes, disease stages, disabilities, sites or populations.
- Clinical misuse: false reassurance, false positives, missed diagnoses, inappropriate treatment decisions or premature deployment.
- Dual use: surveillance, discriminatory profiling or other harmful secondary uses of findings or models.
- Environmental impact, unnecessary scanning and computing costs; inequitable access to resulting technologies.
-->

---
layout: end
color: sand
class: question
hexSeed: 13
title: "Opening discussion 3: Why should others trust your research?"
---

###### Opening discussion · 3 of 3

# Why should others trust your research?

What would convince a sceptical reader?

<!--
Timing: 2 minutes. Seek positive practices rather than further misconduct examples. Total opening discussion: approximately 6–8 minutes. The whiteboard is optional.

**Possible answers: reasons to trust my research**

- Reliability: clear research question, appropriate study design, justified sample size and suitable statistical methods.
- High-quality MRI acquisition, quality control, documented preprocessing and appropriate handling of missing data and artefacts.
- Appropriate AI evaluation: independent patient-level testing, no data leakage, suitable baselines, external validation where relevant.
- Robustness checks, sensitivity analyses, uncertainty estimates, calibration and performance across relevant subgroups.
- Honesty: reporting negative and unexpected results, deviations from plans, limitations and conflicts of interest.
- Transparency: clear protocols, analysis plans or preregistration when appropriate; distinction between exploratory and confirmatory analyses.
- Reproducibility: version-controlled code, software environments, parameters, seeds, data provenance and documented workflows.
- Responsible openness: share code, methods, models and data where lawful and ethically appropriate; explain restrictions and enable controlled access when necessary.
- Independent scrutiny: peer review, replication, code review, independent validation and constructive criticism.
- Respect: protect participants and colleagues; give appropriate credit, use fair authorship and maintain confidentiality.
- Accountability: keep audit trails, disclose errors, correct the record, take responsibility for AI-assisted work and respond to legitimate concerns.
- Competence and oversight: appropriate training, supervision, multidisciplinary collaboration and willingness to seek expert help.

**Facilitator cue**

Later map these answers to ALLEA/TENK: reliability, honesty, respect and accountability. Trust is supported by evidence and practices, not guaranteed by publication or credentials.
-->

---
layout: section
color: dark
hexText: "Ethics"
class: title-middle
---

# Ethics


---
layout: default
---

# Ethics

<br>

- 1 a: a set of **moral principles** : a theory or system of moral values<br>—often used in plural but singular or plural in construction, as in *an elaborate ethics*
  - b: the principles of conduct governing an individual or a group
  - c: a consciousness of moral importance
  - d: a guiding philosophy
- 2 ethics: a set of **moral issues or aspects** (such as rightness)
- 3 ethics: the **discipline** dealing with what is good and bad and with moral duty and obligation

<div class="ref-bottom">Source: <a href="https://www.merriam-webster.com/dictionary/ethics?utm_campaign=sd&utm_medium=serp&utm_source=jsonld" target="_blank" rel="noopener">Merriam-Webster</a></div>

---
layout: default
---

# Ethics is not law

<div class="venn">
<svg viewBox="0 0 700 342" role="img" aria-label="Venn diagram: two partly overlapping circles, Ethics and Law">
  <circle cx="346" cy="171" r="171" class="v-ethics" />
  <circle cx="432" cy="171" r="171" class="v-law" />
  <text x="113" y="171" class="v-label" style="fill: #990000">Ethics</text>
  <text x="585" y="171" class="v-label" style="fill: #1155CC">Law</text>
</svg>
</div>

- In the ideal case they overlap
- Different countries have different overlap
- Things can be **ethical but illegal** (giving humanitarian help without permission), or **legal but unethical** (exploiting loopholes to avoid paying taxes)

<style>
.venn { display: flex; justify-content: center; margin: 0.25rem 0 1rem; }
.venn svg { width: 520px; height: auto; }
.v-ethics { fill: #F4CCCC; fill-opacity: 0.45; }
.v-law { fill: #C9DAF8; fill-opacity: 0.46; }
.v-label { font-size: 44px; font-weight: 700; text-anchor: middle; dominant-baseline: middle; }
</style>

---
layout: default
---

# Ethics and the Normative Cascade

<div class="cascade">
<svg viewBox="-6 -6 670 288" role="img" aria-label="Normative cascade: Ethics leads to Law, Law to Business, Business to Customers, and Customers loop back to Ethics">
  <defs>
    <marker id="nc-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" class="nc-head" />
    </marker>
  </defs>
  <path d="M 606 207 A 294 119 0 0 1 54 146" class="nc-line nc-dash" marker-end="url(#nc-arrow)" />
  <path d="M 135 23.5 A 45.7 45.7 0 0 1 210.7 58" class="nc-line" marker-end="url(#nc-arrow)" />
  <path d="M 300 70.5 A 45.7 45.7 0 0 1 375.7 105" class="nc-line" marker-end="url(#nc-arrow)" />
  <path d="M 467.5 116 A 45.7 45.7 0 0 1 543 150.5" class="nc-line" marker-end="url(#nc-arrow)" />
  <ellipse cx="75" cy="71" rx="75" ry="71" class="nc-oval" /><text x="75" y="71" class="nc-label">Ethics</text>
  <ellipse cx="244" cy="121" rx="75" ry="71" class="nc-oval" /><text x="244" y="121" class="nc-label">Law</text>
  <ellipse cx="414" cy="165" rx="75" ry="71" class="nc-oval" /><text x="414" y="165" class="nc-label">Business</text>
  <ellipse cx="585" cy="206" rx="75" ry="71" class="nc-oval" /><text x="585" y="206" class="nc-label">Customers</text>
</svg>
</div>

- **Ethics** is not **law:** in the ideal case they overlap, in practice they never do.
- **People** decide in what kind of society they want to live and drive ethical principles which are at the base of law
- You can also replace “business” with “government” and “customers” with “citizens”.

<div class="ref-bottom">Reference: Floridi, L. (2023). The ethics of artificial intelligence: Principles, challenges, and opportunities.</div>

<style>
.cascade { margin: 0 0 0.75rem; }
.cascade svg { width: 480px; height: auto; display: block; }
.nc-oval { fill: #fff; stroke: #000; stroke-width: 1.5; }
.nc-label { font-size: 20px; text-anchor: middle; dominant-baseline: middle; fill: #000; }
.nc-line { fill: none; stroke: #000; stroke-width: 2; }
.nc-dash { stroke-dasharray: 7 5; }
.nc-head { fill: #000; }
</style>

---
layout: default
title: "Ethics, law and research"
---

<ResearchVenn />

---
layout: default
title: "Research ethics, integrity and compliance"
---

<ResearchVenn labels="full" />

---
layout: default
title: "Research ethics, integrity and compliance: definitions"
---

<ResearchVenn labels="full" />

<div class="rv-box rv-integrity">

<span class="rv-term" style="color: #00A040">Research integrity</span> primarily concerns the **practice**, **researchers' actions and behaviours** following the rules and regulations governing their disciplines: **Reliability, Honesty, Respect, Accountability** (ALLEA) and avoiding **research misconduct** (Fabrication, Falsification, Plagiarism)

</div>

<div class="rv-box rv-ethics-box">

<span class="rv-term" style="color: #990000">Research ethics</span> is a set of **principles** that researchers must follow when conducting research: **Beneficence, Non-maleficence, Autonomy, Justice** (Beauchamp & Childress, 2019)

</div>

<div class="rv-box rv-compliance">

<span class="rv-term" style="color: #1155CC">Research compliance</span> involves the **adherence** to regulations, directives, and national laws that apply to research and research outputs

<p class="rv-laws">General Data Protection Regulation, Dual Use and Export Control regulation, Sanctions regulation, Medical Device Regulation, Clinical Trial regulation, Animal Welfare directive, Finnish Act on the Secondary Use of Health and Social Data …</p>

</div>

<style>
/* Text boxes placed as in slide 23 of the doctoral course pptx; !important because the theme sets position: relative */
.slidev-layout .rv-box { position: absolute !important; }
.slidev-layout .rv-box p { font-size: 0.85rem; line-height: 1.3; margin: 0; }
.slidev-layout .rv-term { font-weight: 700; }
.slidev-layout .rv-integrity { left: 606px; top: 30px; width: 330px; }
.slidev-layout .rv-ethics-box { left: 50px; top: 120px; width: 240px; }
.slidev-layout .rv-compliance { left: 640px; top: 370px; width: 300px; }
.slidev-layout .rv-box p.rv-laws { font-size: 0.7rem; font-weight: 600; margin-top: 0.3rem; }
</style>

---
layout: section
color: dark
hexText: "Research\nEthics"
class: title-middle
---

# Research Ethics

Research ethics principles, and risk mitigation

---
layout: default
title: "Five principles: four from bioethics, one added for AI"
---

# Five principles of ethics
Four from bioethics (Beauchamp, T. & Childress, J. (2019). Principles of Biomedical Ethics, 8th ed.) and one added for AI (Floridi, L. (2023). The Ethics of Artificial Intelligence)

<div class="compact">

| **Principle** | **Meaning** | **In medical imaging** |
| --- | --- | --- |
| **Beneficence** | Do only good: Promote well-being of individuals and society | A brain MRI study that could enable earlier diagnosis of Alzheimer's disease |
| **Nonmaleficence** | Do no harm: avoid harm and minimize risks (e.g. privacy and security) | Deface brain scans before sharing; avoid unnecessary radiation dose (CT, PET) |
| **Autonomy** | Respect individuals' rights to make informed decisions about their lives | Participants choose whether they want to be told about incidental findings |
| **Justice** | Ensure fairness in the distribution of benefits, risks, and resources | Check that the model works as well across scanners, sites, sexes and age groups |
| **Explicability** | Make AI understandable and accountable | Radiologists can see which image regions drove an AI finding, and why it failed |

</div>


---
layout: default
title: "Ethics review starts with listing the issues"
---

###### Research Ethics

# Research ethics requires pre-evaluation of risks before conducting research that can cause harm

**Horizon Europe ethics issues table** ([guidance](https://ec.europa.eu/info/funding-tenders/opportunities/docs/2021-2027/common/guidance/how-to-complete-your-ethics-self-assessment_en.pdf))

<div class="grid-2">
<div>

1. Human embryonic stem cells and human embryos
2. **Humans**
3. Human cells and tissues
4. **Personal data**
5. Animals

</div>
<div>

6. Non-EU countries
7. Environment, health and safety
8. **Artificial intelligence**
9. Other ethics issues

Cross-cutting: potential **misuse** of results. Dual use is handled in the separate security self-assessment.

</div>
</div>

A typical data science project ticks 2, 4 and 8, and sometimes 6.

<div class="ref-bottom">More: <a href="https://www.aalto.fi/en/for-personnel-highlights-and-support-for-your-work/different-perspectives-to-research-ethics-how-to-make-an-ethics-self-assessment-in-research-projects" target="_blank" rel="noopener">Aalto: how to make an ethics self-assessment</a></div>

<!--
This is the official list from "How to complete your ethics self-assessment" (v2.0, 2021).
-->

---
layout: default
---

###### Research Ethics

# Ethical pre-review in Finland

<div class="prereview">
<div>

1. **Medical research** (Medical Research Act 488/1999): opinion from a regional medical research ethics committee, e.g. [HUS](https://www.hus.fi/tutkimus-ja-opetus/tutkijan-palvelut/sahkoiset-palvelut-tutkijalle), before starting
    - **Clinical drug trials:** [Tukija](https://tukija.fi/en/frontpage) gives the ethics opinion for every trial, academic or commercial; Fimea authorises
    - **Clinical investigations of medical devices:** Fimea (MDR) plus an ethics committee opinion
2. **Non-medical research:** review by a university ethics committee ([e.g. at Aalto](https://www.aalto.fi/en/services/research-ethics-review-research-ethics-committee)) only if one of these applies ([TENK 2019](https://www.tenk.fi/sites/tenk.fi/files/Ihmistieteiden_eettisen_ennakkoarvioinnin_ohje_2019.pdf)):
    1. deviates from **informed consent**
    2. intervenes in **physical integrity**
    3. involves **minors under 15** without parental consent
    4. uses exceptionally **strong stimuli**
    5. may cause **mental harm** beyond daily life
    6. may **threaten the safety** of participants or researchers

</div>
<div class="card yellow warning-card">
  <img src="/images/warning.svg" alt="Warning icon">
  <p><strong>Most studies on existing data, and most industry research, need no ethics review. The ethical judgement then stays with you.</strong></p>
</div>
</div>

<style>
.prereview { display: grid; grid-template-columns: minmax(0, 3fr) minmax(0, 1fr); gap: 1.5rem; align-items: end; }
.warning-card img { width: 64px; height: 64px; border-radius: 0; margin-bottom: 0.5rem; }
</style>

<!--
Tukija reviews all clinical drug trials, not only industry ones. Clinical investigations of medical devices go through Fimea.
-->

---
layout: default
title: "Industry research has no mandatory ethics review"
---

###### Research Ethics

# Industry research has no mandatory ethics review

- Companies experiment on users every day (A/B tests); most are product decisions, not research
- **<a href="https://www.pnas.org/doi/10.1073/pnas.1320040111">Facebook, 2014</a>:** news feeds of 689,003 users were altered for one week to test emotional contagion. Consent relied on the data use policy; the journal later added an editorial expression of concern
- Possible solutions: risks mitigation in EU:
    - **Data Protection Impact Assessment** (GDPR Art 35)
    - **Fundamental Rights Impact Assessment** for some deployers of high-risk AI (AI Act Art 27)
    - **Conformity assessment** for regulated products
    - internal review boards, staff, reputation

<div class="card dark small">

**Note:** companies that claim "scientific research" for GDPR's research rules must match the six factors ([EDPB Guidelines 1/2026](https://www.edpb.europa.eu/documents/guideline/guidelines-12026-on-processing-of-personal-data-for-scientific-research_en)):

1. **Methodical and systematic approach** 
2. **Adherence to ethical standards** 
3. **Verifiability and transparency**
4. **Autonomy and independence**
5. **Objectives of the research**
6. **Potential to contribute to scientific knowledge**

</div>

<style>
.card.dark { font-size: 0.8rem; line-height: 1.35; margin-top: 0.6rem; }
.card.dark p { margin-bottom: 0.3rem; }
.card.dark ol { margin: 0; }
</style>

<!--
The question is not whether companies care about ethics, but which mechanisms push ethics into them.
-->

---
layout: section
color: dark
hexText: "RI"
class: title-middle
title: "Research integrity"
---

# Research integrity

Reliability, honesty, respect, accountability, and what violates them

---
layout: default
title: "ALLEA principles and the Finnish Code of Conduct for Research Integrity"
---

###### Research integrity

# ALLEA principles (2023) and Finnish Code of Conduct for RI (2023)

<div class="ref-line"><a href="https://doi.org/10.26356/ECOC" target="_blank" rel="noopener">ALLEA: The European Code of Conduct for Research Integrity (2023)</a> · <a href="https://tenk.fi/sites/default/files/2023-11/RI_Guidelines_2023.pdf" target="_blank" rel="noopener">The Finnish Code of Conduct for Research Integrity (TENK 2023)</a></div>

<div class="grid-4">
<div class="card">

### Reliability

Ensuring the quality of research, reflected in the design, methodology, analysis, and use of resources.

</div>
<div class="card">

### Honesty

Developing, undertaking, reviewing, reporting, and communicating research in a transparent, fair, full, and unbiased way.

</div>
<div class="card">

### Respect

Towards colleagues, research participants, research subjects, society, ecosystems, cultural heritage, and the environment.

</div>
<div class="card">

### Accountability

For the research from idea to publication, for its management and organisation, for training, supervision, and mentoring, and for its wider societal impacts.

</div>
</div>

---
layout: default
title: "Violation of research integrity"
---

###### Research integrity

# Violation of research integrity

<div class="ref-line"><a href="https://doi.org/10.26356/ECOC" target="_blank" rel="noopener">ALLEA: The European Code of Conduct for Research Integrity (2023)</a> · <a href="https://tenk.fi/sites/default/files/2023-11/RI_Guidelines_2023.pdf" target="_blank" rel="noopener">The Finnish Code of Conduct for Research Integrity (TENK 2023)</a></div>

<div class="grid-3">
<div class="card dark">

### Fabrication

Making up data or results and recording them as if they were real.

</div>
<div class="card dark">

### Falsification

Manipulating research materials, equipment, images, or processes, or changing, omitting, or suppressing data or results without justification.

</div>
<div class="card dark">

### Plagiarism

Using other people's work or ideas without giving proper credit to the original source.

</div>
</div>

<div class="card yellow">

**Plagiarism vs. Intellectual Property Rights = Research Ethics vs Law**

<div class="grid-2">
<div>

**Plagiarism:** <u>unacknowledged</u> use of another person's work

</div>
<div>

**IPR infringement:** <u>unauthorised</u> use of another person's work

</div>
</div>
</div>

<style>
.slidev-layout .card.yellow .grid-2 { margin-bottom: 0; margin-top: 0.4rem; }
</style>

---
layout: default
title: "Violations of research integrity, questionable research practices"
---

###### Research integrity

# Violations of research integrity, questionable research practices

<div class="grid-3">
<div>

- **Fabrication**
- **Falsification**
- **Plagiarism**
- Conflict of interests
- Misusing seniority to encourage violations or to advance one's career
- Delaying or hampering the work of others (malicious peer reviewer)

</div>
<div>

- Misusing statistics
- Hiding the use of AI in the research process
- Withholding data or results without justification
- Chopping up results to increase number of publications (salami)
- Selective or inaccurate citing
- Expand citations to please editors/reviewers/friends

</div>
<div>

- Manipulating authorship
- Self-plagiarism
- Establishing or supporting predatory journals
- Reviewers cartels
- Misinterpreting achievements (pump that CV)
- Falsely accusing others of misconduct
- Ignoring RI violations

</div>
</div>

<div class="ref-bottom">Source: <a href="https://tenk.fi/sites/default/files/2023-11/RI_Guidelines_2023.pdf" target="_blank" rel="noopener">The Finnish Code of Conduct for Research Integrity (TENK 2023)</a>, <a href="https://doi.org/10.26356/ECOC" target="_blank" rel="noopener">ALLEA (2023)</a></div>

---
layout: end
color: sand
class: question aalto-red
hexSeed: 14
title: "Questionable research practices"
---

###### Responsible research methods

# Questionable research practices

a.k.a. sloppy research

---
layout: default
title: "From integrity to misconduct"
---

###### Questionable research practices

# From integrity to misconduct

<div class="qrp-figure">
  <IntegritySpectrum />
</div>

<div class="ref-bottom">Redrawn after René Bekkers, <a href="https://slideplayer.com/slide/7787128/" target="_blank" rel="noopener">slideplayer.com/slide/7787128</a></div>

<style>
.qrp-figure { display: flex; justify-content: center; height: 340px; }
</style>

---
layout: image-right
image: /images/bias-toast.jpg
class: fit-image
title: "Problems caused by researchers: 1. Biases"
---

###### Problems caused by researchers

# 1. Biases

- **Unconscious bias / confirmatory bias** / seeing patterns that are not there
- … which leads to **irreproducible findings** or to the **file drawer effect**

<div class="ref-bottom">Source: Dorothy Bishop, <a href="https://www.slideshare.net/slideshow/what-is-the-reproducibility-crisis-in-science-and-what-can-we-do-about-it/61652020" target="_blank" rel="noopener">"What is the reproducibility crisis in science and what can we do about it?"</a></div>

---
layout: default
title: "Problems caused by researchers: 2. Statistics"
---

###### Problems caused by researchers

# 2. Statistics

<div class="grid-2">
<div>

- **Failure to understand statistics**
- … which leads to **p-hacking**: trying multiple analyses and reporting only those that reached statistical significance
- A huge bias towards **false positives** (irreproducibility) and consequent **publication bias** (HARKing, file drawer effect)
- In **machine learning**, data leakage and weak validation give **over-optimistic performance** that does not hold on new data

</div>
<div class="stack">
<div class="card stats-terms">

### Classical statistics

Multiple comparisons · File-drawer problem · Pseudoreplication · Significance questing · Data mining, dredging, torturing · Hypothesizing after the results are known (**HARKing**) · Data snooping · Selective outcome reporting · Silent multiplicity · Specification searching · **P-hacking**

</div>
<div class="card stats-terms">

### Machine learning

**Data leakage** (e.g. scans of the same subject in training and test sets, preprocessing fitted on all data) · Tuning on the **test set** · **Shortcut learning** from confounders (scanner, site) · No **external validation** · Weak **baselines** · Cherry-picked **metrics**

</div>
</div>
</div>

<div class="ref-bottom">Goodman, S. N., Fanelli, D., & Ioannidis, J. P. (2016). <a href="https://doi.org/10.1126/scitranslmed.aaf5027" target="_blank" rel="noopener">What does research reproducibility mean?</a> <em>Science Translational Medicine</em>, 8(341), 341ps12.<br>Kapoor, S., & Narayanan, A. (2023). <a href="https://doi.org/10.1016/j.patter.2023.100804" target="_blank" rel="noopener">Leakage and the reproducibility crisis in machine-learning-based science</a>. <em>Patterns</em>, 4(9), 100804.</div>

<style>
.slidev-layout .stack { gap: 0.6rem; }
.slidev-layout .stats-terms { padding: 0.6rem 0.9rem; }
.slidev-layout .stats-terms h3 { font-size: 1rem; margin: 0 0 0.25rem; }
.slidev-layout .stats-terms p { font-size: 0.78rem; line-height: 1.4; }
</style>

---
layout: default
title: "Problems caused by researchers: 3. Data secrecy"
---

###### Problems caused by researchers

# 3. Data secrecy

<div class="qrp-figure">
  <DataSecrecySpectrum />
</div>

<div class="ref-bottom">Redrawn after: <a href="https://blogs.lse.ac.uk/impactofsocialsciences/2015/07/03/data-secrecy-bad-science-or-scientific-misconduct/" target="_blank" rel="noopener">Is withholding your data simply bad science, or should it fall under scientific misconduct?</a> (LSE Impact Blog, 2015)</div>

<style>
.qrp-figure { display: flex; justify-content: center; height: 350px; }
</style>

---
layout: default
title: "Problems caused by researchers: 4. Questionable measurement practices"
---

###### Problems caused by researchers

# 4. Questionable measurement practices

- What is your **construct**?
- **Why and how** did you select your measure?
- What measure did you use to **operationalize** the construct?
- How did you **quantify** your measure?
- Did you **modify the scale**? And if so, how and why?
- Did you create a measure **on the fly**?

<div class="ref-bottom">Flake, J. K., & Fried, E. I. (2020). <a href="https://doi.org/10.1177/2515245920952393" target="_blank" rel="noopener">Measurement schmeasurement: Questionable measurement practices and how to avoid them</a>. <em>Advances in Methods and Practices in Psychological Science</em>, 3(4), 456–465.</div>

---
layout: default
title: "Summary of QRPs and solutions"
---

###### Questionable research practices

# Summary of QRPs and solutions

<div class="compact">

| **QRP** | **Solution** |
| --- | --- |
| **Unconscious or confirmatory bias** | Eradicate the subjectivity from methods, automate data collection and analysis, make data and methods open. For a list of biases: [catalogofbias.org](https://catalogofbias.org/biases/) |
| **Methodological (statistical) issues** | Larger N, simulated data, separate replication dataset, blind analysis with masked data, [**pre-registration**](https://www.cos.io/initiatives/prereg) of analysis and [**registered reports**](https://www.cos.io/initiatives/registered-reports), more stringent statistical thresholds |
| **Data secrecy** | Data is available or not, nothing in between. New ways of sharing personal research data in the age of GDPR, e.g. [PublicnEUro](https://publicneuro.eu/) |
| **Questionable measurement practices** | More robust theory, more robust measurement, focusing on phenomena with stronger effect |

</div>

---
layout: end
color: dark
class: question
hexSeed: 15
title: "And what about generative AI tools?"
---

# And what about generative Artificial Intelligence tools?

We don't have time for this today, but see these slides:<br>
[eglerean.github.io/genAI_researchintegrity](https://eglerean.github.io/genAI_researchintegrity/) · source on [GitHub](https://github.com/eglerean/genAI_researchintegrity)

---
layout: section
color: dark
hexText: "RC"
class: title-middle
title: "Research compliance"
---

# Research compliance

The law

---
layout: default
title: "Some laws that apply to research"
---

###### Research compliance

# Some laws that apply to research

<div class="grid-4 laws">
  <div class="card"><h3>Personal data</h3><ul><li><a href="https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng" target="_blank" rel="noopener">GDPR 2016/679</a> (Art. 9 and 89 for research)</li><li><a href="https://www.finlex.fi/fi/lainsaadanto/2018/1050" target="_blank" rel="noopener">Finnish Data Protection Act 1050/2018</a></li></ul></div>
  <div class="card"><h3>Health and social data</h3><ul><li><a href="https://findata.fi/en/services-and-instructions/legislation/" target="_blank" rel="noopener">Finnish Secondary Use Act 552/2019</a> (Findata)</li><li><a href="https://eur-lex.europa.eu/eli/reg/2025/327/oj/eng" target="_blank" rel="noopener">EHDS 2025/327</a></li></ul></div>
  <div class="card"><h3>Medical research</h3><ul><li><a href="https://www.finlex.fi/fi/lainsaadanto/1999/488" target="_blank" rel="noopener">Finnish Medical Research Act 488/1999</a></li><li><a href="https://eur-lex.europa.eu/eli/reg/2014/536/oj/eng" target="_blank" rel="noopener">Clinical Trials Regulation 536/2014</a></li><li><a href="https://eur-lex.europa.eu/eli/reg/2017/745/oj/eng" target="_blank" rel="noopener">Medical Device Regulation 2017/745</a></li></ul></div>
  <div class="card"><h3>Artificial intelligence</h3><ul><li><a href="https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng" target="_blank" rel="noopener">AI Act 2024/1689</a>: <a href="https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-2" target="_blank" rel="noopener">research exclusion (Art. 2)</a>, <a href="https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-5" target="_blank" rel="noopener">prohibited (Art. 5)</a>, <a href="https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3" target="_blank" rel="noopener">high-risk (Annex III)</a></li></ul></div>
  <div class="card"><h3>Export control and sanctions</h3><ul><li><a href="https://eur-lex.europa.eu/eli/reg/2021/821/oj/eng" target="_blank" rel="noopener">Dual-Use Regulation 2021/821</a></li><li>EU sanctions; <a href="https://um.fi/services-and-guidelines-for-export-control" target="_blank" rel="noopener">Finnish Ministry for Foreign Affairs</a></li><li><a href="https://www.aalto.fi/en/services/responsible-internationalisation-export-control-sanctions-and-research-security" target="_blank" rel="noopener">Aalto: export control and research security</a></li></ul></div>
  <div class="card"><h3>Animals and hazardous materials</h3><ul><li><a href="https://eur-lex.europa.eu/eli/dir/2010/63/oj/eng" target="_blank" rel="noopener">Animal Welfare Directive 2010/63</a></li><li><a href="https://eur-lex.europa.eu/eli/reg/2006/1907/oj/eng" target="_blank" rel="noopener">REACH 1907/2006</a>, <a href="https://eur-lex.europa.eu/eli/dir/2009/41/oj/eng" target="_blank" rel="noopener">GMO contained use 2009/41</a></li><li><a href="https://eur-lex.europa.eu/eli/dir/2013/59/oj/eng" target="_blank" rel="noopener">Radiation safety 2013/59</a></li></ul></div>
  <div class="card"><h3>Sharing data, software, results</h3><ul><li><a href="https://eur-lex.europa.eu/eli/dir/2019/790/oj/eng" target="_blank" rel="noopener">Copyright Directive 2019/790</a></li><li><a href="https://eur-lex.europa.eu/eli/dir/2016/943/oj/eng" target="_blank" rel="noopener">Trade Secrets Directive 2016/943</a></li><li><a href="https://eur-lex.europa.eu/eli/reg/2023/2854/oj/eng" target="_blank" rel="noopener">Data Act 2023/2854</a></li></ul></div>
  <div class="card"><h3>Partners and products</h3><ul><li><a href="https://eur-lex.europa.eu/eli/reg/2014/651/oj/eng" target="_blank" rel="noopener">State aid rules (GBER 651/2014)</a></li><li><a href="https://eur-lex.europa.eu/eli/reg/2024/2847/oj/eng" target="_blank" rel="noopener">Cyber Resilience Act 2024/2847</a></li><li><a href="https://eur-lex.europa.eu/eli/dir/2024/2853/oj/eng" target="_blank" rel="noopener">Product Liability Directive 2024/2853</a></li></ul></div>
</div>

<div class="ref-bottom">More: <a href="https://eglerean.github.io/ethicscourse/" target="_blank" rel="noopener">Responsible Research mind map and triage checklist</a> · <a href="https://digibeetle.eu/legislation-tracker/" target="_blank" rel="noopener">EU legislation tracker</a></div>

<style>
.slidev-layout .laws .card { padding: 0.6rem 0.75rem; }
.slidev-layout .laws h3 { font-size: 1.05rem; margin: 0 0 0.3rem; }
.slidev-layout .laws ul { margin: 0; }
.slidev-layout .laws li { font-size: 0.76rem; line-height: 1.3; margin: 0.15rem 0; }
</style>

---
layout: section
color: dark
class: title-middle
title: "Conclusion"
---

# Conclusion

---
layout: default
title: "Summary"
---

###### Conclusion

# Summary

To be a responsible researcher, it is important to be aware of:

<div class="grid-3">
<div class="card" style="border-top: 6px solid #990000;">

### Research ethics

The principles that guide **what research we do** and **how we treat those affected** by it

</div>
<div class="card" style="border-top: 6px solid #00A040;">

### Research integrity

The practices that make research **trustworthy**: reliability, honesty, respect, accountability

</div>
<div class="card" style="border-top: 6px solid #1155CC;">

### Research compliance

The **laws** and binding rules that apply to research and its outputs

</div>
</div>

<div class="card dark">

**Not covered today:** **research security**, protecting research from foreign interference and misuse ([European Commission](https://research-and-innovation.ec.europa.eu/strategy/strategy-research-and-innovation/europe-world/international-cooperation/strategic-autonomy-and-european-economic-and-research-security_en)), and **research safety**, e.g. lab safety.

</div>

---
layout: end
color: sand
class: question
hexSeed: 16
title: "Take-home message"
---

###### Take-home message

# Trust your local experts, and do ask for help

Keeping up with all the ethics principles, integrity rules and laws can be overwhelming.<br>
Your university has experts who can help you.

---
layout: end
hexText: "EIC"
---

# Thank you!

Slides and source: [github.com/eglerean/eth-int-comp](https://github.com/eglerean/eth-int-comp)
