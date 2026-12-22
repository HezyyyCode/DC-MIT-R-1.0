# DC-MIT-R 1.0

**DeClaude MIT-Style Restricted Source License**

![License: Source-available](https://img.shields.io/badge/license-source--available-orange)
![OSI Approved: No](https://img.shields.io/badge/OSI%20approved-no-red)
![SPDX: LicenseRef-DeClaude-1.0](https://img.shields.io/badge/SPDX-LicenseRef--DeClaude--1.0-blue)

> A source-available, MIT-style license that permits broad reuse but excludes Anthropic PBC, its affiliates, and Claude-related products.  
> **Not the MIT License. Not OSI-approved open source.**

---

## What is this?

**DC-MIT-R 1.0** is a custom source-available license based on the MIT License. It keeps the permissive structure of MIT — use, copy, modify, distribute, sublicense — but adds a **No-Claude restriction**.

The intent is simple:

- Allow broad use by individuals, companies, researchers, and open projects;
- Exclude Anthropic PBC, its affiliates, and Claude-related products from using the Work;
- Prevent downstream recipients from passing the Work to an Excluded Party.

This is **not** an open source license. It is a restricted source-available license.

---

## At a glance

| | |
|---|---|
| Full name | DeClaude MIT-Style Restricted Source License 1.0 |
| Short name | DC-MIT-R 1.0 |
| SPDX identifier | `LicenseRef-DeClaude-1.0` |
| License type | Source-available, restricted |
| OSI approved | No |
| MIT License | No, MIT-style only |
| Commercial use | Allowed for non-Excluded Parties |
| Named restriction | Anthropic PBC, its affiliates, and Claude-related products |
| Derivative works | Must remain under the same license |
| Warranty | Provided “as is” |

---

## What you may do

Subject to the license terms, a non-Excluded Party may:

- Use the Work for any lawful purpose;
- Copy and modify the Work;
- Merge and publish the Work;
- Distribute and sublicense the Work under the same license;
- Use the Work commercially.

## What you may not do

- Use the Work if you are an Excluded Party;
- Provide the Work to an Excluded Party;
- Use an Excluded Product — including Claude or Claude Code — to access, copy, ingest, train on, evaluate, store, or generate outputs from the Work;
- Distribute the Work or a derivative work under a different or more permissive license;
- Remove the license notice or the No-Claude restriction;
- Claim that the Work is open source, MIT licensed, or OSI-approved.

---

## Definitions

### Excluded Party

Anthropic, PBC, its successors and assigns, entities under common control with it, and their officers, directors, employees, contractors, or agents when acting for or on behalf of those entities.

### Excluded Product

Any product, service, model, bot, crawler, scraper, API, training pipeline, evaluation harness, or automated system owned, operated, or controlled by Anthropic, PBC or its affiliates, including Claude, Claude Code, ClaudeBot, Claude-Web, Claude-User, Claude-SearchBot, anthropic-ai, and any successor or internal research model.

### Work

The project’s source code, object code, documentation, research, prose, benchmarks, datasets, model weights, configurations, and associated files.

---

## Not open source

This license does **not** meet the OSI Open Source Definition because it discriminates against specific persons or groups and against a specific product. It also does not satisfy the FSF Free Software Definition.

Use the correct description:

> **Source-available, non-open-source. Custom license: LicenseRef-DeClaude-1.0.**

Do **not** use:

- “Open source”
- “MIT licensed”
- “OSI-approved”
- “MIT + No Claude” as if it were still MIT

---

## Relationship to MIT and MIT-NC

| License | Open source | Commercial use | Restriction |
|---|---|---|---|
| MIT | Yes | Allowed | None |
| MIT-NC | No | Generally prohibited | Non-commercial only |
| DC-MIT-R 1.0 | No | Allowed for non-Excluded Parties | Anthropic / Claude excluded |

DC-MIT-R is **not** MIT-NC. MIT-NC restricts commercial use generally; DC-MIT-R restricts a named company and product.

---

## How to apply this license

1. Copy the full license text into a `LICENSE` file.
2. Replace `[Licensor]` and `[Project Name]` with your details.
3. Add the SPDX identifier to source files:

   ```text
   SPDX-License-Identifier: LicenseRef-DeClaude-1.0
