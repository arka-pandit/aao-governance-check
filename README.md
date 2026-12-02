# A/A/O Governance Check

A companion tool to the whitepaper **Responsible AI in Life Cycle Assessment: A Practitioner Framework for Governance, Disclosure, and Accountability** (Pandit, 2026, Version 1.0), https://doi.org/10.5281/zenodo.23676064.

Pick an LCA task, set the stakes, and get:

- the task's default **Assist / Augment / Owned** governance tier from the Automation Map (19 tasks), or a suggested tier for a task that is not on the map;
- a suggested **verification intensity** (Standard, Enhanced, Intensive);
- a suggested emphasis across the nine governance checkpoints;
- a draft **AI Use & Governance Record**, which you can copy or download as a `.txt` file;
- an optional **practitioner override** of the tier, with a required written rationale.

Live page: https://arka-pandit.github.io/aao-governance-check/

## What it is, and is not

It is a decision aid that implements an independent practitioner framework. It is not an ISO interpretation, requirement, or conformity standard, and it is not issued or endorsed by any employer, standards organization, or professional association. Tiers are default governance classifications, not universal rules. A different tier may be justified where the practitioner documents the rationale and applies equivalent or stronger controls.

## How the rules work

- **Tier:** taken from the Automation Map (v1.0). For a task not on the map, the tool asks whether the AI would retrieve, transform, or decide, and whether the task shapes the study's design or conclusions.
- **Verification intensity:** four stakes questions (contribution to results, consequence of error, data quality, checkability) are each scored 0 to 2, giving an indicative stakes score out of 8. An indicative score of 3 or more is Enhanced and 6 or more is Intensive. A public comparative claim or regulatory use sets a floor of Enhanced.
- **Minimum verification:** each tier carries its own minimum, and the intensity builds on it. For OWNED tasks the guidance centres on the practitioner's own recorded reasoning, not only on spot-checking AI output.
- **Checkpoint emphasis:** Core, Apply, or Light touch for each of the nine checkpoints, based on the tier and the intensity. An override never lowers the emphasis below the default tier's level.
- **Confidentiality:** if confidential data is involved and the tool is not confirmed as approved for it, the page flags that Checkpoint 9 is not met.

**These thresholds and emphasis levels are simple heuristics. They have not been empirically validated, they are not in the whitepaper or in ISO 14040/14044, and they do not certify a study.** They are shown openly so that you can disagree with them. Issues and pull requests that challenge them are welcome.

## Privacy

Everything runs in your browser. Nothing you enter is sent anywhere, and the page loads no external fonts, scripts, or analytics. As with any web page, the host (GitHub Pages) can see that the page was requested.

## License and reuse

© 2026 Arka Pandit. Licensed under the Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0): https://creativecommons.org/licenses/by-nc/4.0/. The full text is in [`LICENSE`](LICENSE).

Noncommercial sharing and adaptation are permitted with appropriate attribution and identification of changes.

**Additional practitioner permission:** The author also permits organizations, including commercial entities, to reproduce and adapt the framework's published materials for use in their own LCA practice, internal quality assurance, and client-specific reports, provided appropriate attribution is maintained.

Reproduction or adaptation of the copyrighted framework materials, Automation Map, or governance templates for incorporation into commercial software products, training or certification offerings, or other products or services offered commercially requires separate written permission. Commercial licensing inquiries may be directed to pandit_arka@outlook.com.

Adaptations do not imply endorsement by the author.

Creative Commons advises against using its licenses for software. This repository uses CC BY-NC 4.0 deliberately, to match the whitepaper's noncommercial terms.

## How to cite

Pandit, A. (2026). *A/A/O Governance Check* (Version 1.0.0) [Software]. https://github.com/arka-pandit/aao-governance-check

and the whitepaper it accompanies:

Pandit, A. (2026). *Responsible AI in Life Cycle Assessment: A Practitioner Framework for Governance, Disclosure, and Accountability* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.23676064

GitHub's "Cite this repository" button reads `CITATION.cff`.

## Run or host it

It is a single static file, `index.html`, with no build step and no dependencies. Open it in a browser, or publish it with GitHub Pages (Settings, Pages, branch `main`, folder `/`).

## Feedback

Disagreements with a task rating, a threshold, or a record field are the most useful input for the next version. Open an issue, or write to pandit_arka@outlook.com.
