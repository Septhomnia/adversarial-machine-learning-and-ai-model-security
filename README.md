# Adversarial Machine Learning and AI Model Security

> **Academic research project.** This repository contains a university group
> project (a literature-review report and a presentation) completed for
> *Cyber Security (1400002063)*, Assessment 3, Fall 2026–2027, Department of
> Software and Computer Engineering, Faculty of Engineering and Natural
> Sciences, Istanbul Atlas University. It is student coursework, not
> peer-reviewed research or professional security guidance.

## Overview

AI models are used in healthcare, autonomous vehicles and finance, where errors
can cause financial loss or harm to people. This project examines how machine
learning models can be attacked, which weaknesses those attacks exploit, and
how such systems can be better protected. Attacks are analysed through the CIA
Triad (confidentiality, integrity and availability).

## Research scope

| Area | Topics covered |
|---|---|
| Background | History of adversarial machine learning, machine learning fundamentals, AI model security and the CIA Triad |
| Literature review | Attack taxonomy; evasion, data poisoning and backdoor attacks; white-box and black-box threat models; case studies in embodied AI/robotics and healthcare/medical imaging |
| Potential vulnerabilities | Sensitivity to input changes, untrusted training data, dependence on third-party models, public prediction interfaces, information leakage about training data |
| Recommendations | Model robustness, adversarial training, limits of defensive distillation, input validation and anomaly detection, data protection and access control, secure deployment and monitoring, defense-in-depth, comparative evaluation of defenses |

**Method:** literature-based analysis of academic papers and NIST publications
(the full reference list is in the report). The project contains no attack code
and no datasets.

**Main conclusion:** evasion, data poisoning and backdoor attacks can undermine
the reliability of AI systems. No single defense is sufficient, so layered
defenses and regular testing are recommended.

## Repository contents

| File | Description |
|---|---|
| [`docs/report/CS29-T08-1400002063-A3-CyberSecurity_Report.pdf`](docs/report/CS29-T08-1400002063-A3-CyberSecurity_Report.pdf) | Public version of the full written report (PDF, 16 pages) |
| [`docs/presentation/CS29-T08-1400002063-A3-CyberSecurity_Presentation.pptx`](docs/presentation/CS29-T08-1400002063-A3-CyberSecurity_Presentation.pptx) | Public version of the project presentation (PowerPoint, 15 slides) |
| [`CITATION.cff`](CITATION.cff) | Citation metadata |
| [`CHECKSUMS.sha256`](CHECKSUMS.sha256) | SHA-256 hashes of the two documents |

The documents in this repository are the public versions of the authors'
academic project. They are included unmodified, exactly as provided by the
authors. To verify them, run `sha256sum -c CHECKSUMS.sha256` from the
repository root.

## Contributors

Group CS29 · Topic T08

| Member | Contribution (report sections) |
|---|---|
| Esra Rüzgar (Team Lead) | 3.5–3.6, 6 |
| Belinay Biçen | 3.1–3.4 |
| Halit Bingöl | 4 |
| Işılay Küçük | 5 |
| Taha Alp Kaya | 1–2 |

Instructor: Dr. Ahmed El-Hadad

## How to cite

See [`CITATION.cff`](CITATION.cff), or use GitHub's "Cite this repository"
button.

## Copyright and Usage

© 2026 Esra Rüzgar, Belinay Biçen, Halit Bingöl, Işılay Küçük and Taha Alp
Kaya. All rights reserved.

No open-source or Creative Commons license has been applied to this repository.
You may read the documents and link to them. Any other use, including copying,
redistribution or adaptation, requires the authors' permission.

Not owned by the authors:
- The Istanbul Atlas University name and logo belong to the university and
  appear only to identify the institution. This project is not endorsed by it.
- Third-party works cited in the references remain the property of their
  respective authors and publishers.
- Third-party design assets, images and fonts in the presentation remain under
  their own licenses.

**Academic integrity:** this is submitted coursework. Do not submit it, or any
part of it, as your own work. Cite it if you draw on it.

**Disclaimer:** provided for educational purposes, as is, without warranty. It
may contain errors and is not professional security advice.
