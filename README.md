# SocialPilot AI

**An enterprise AI social-media editor MVP with human approval at its core.**

SocialPilot AI helps a small business owner run a social-media presence without handing the keys to an unsupervised AI. The system researches trends, proposes topics, drafts posts, checks facts and claim risk, and then stops. **Nothing is published until a human approves the exact final version.** Approval applies to that version only — edit the text, image, audience, or destination, and the post goes back for review.

This repository ships with a demo brand, **毛孩日常 PawDaily** (pet daily-care goods for cat, dog, and rabbit owners, with Fifi the rabbit as mascot), so the whole pipeline can be read end to end. PawDaily is a demonstration brand: its products are illustrative, not real products for sale, and no revenue or performance figures are claimed.

> 繁中摘要：SocialPilot AI 是企業 AI 社群編輯 MVP。系統負責趨勢研究、主題提案、文案草稿、事實查證與宣稱風險審核，但**未經人工核准絕不發布**；核准只對核准當下的 exact 版本有效，任何修改都要重新審核。本 repo 以寵物日常照護示範品牌「毛孩日常 PawDaily」（吉祥物為兔子 Fifi）呈現完整流程，產品為示意、非真實上市商品。


![SocialPilot AI 工作流程](assets/workflow.svg)

| 每日總覽 | 內容審核中心 |
|---|---|
| ![每日總覽示範畫面](assets/dashboard-overview.svg) | ![內容審核中心示範畫面](assets/review-center.svg) |

<p align="center"><img src="assets/sample-post.svg" width="420" alt="PawDaily 示範貼文"></p>

## Why human approval is the product

Most AI content tools optimize for volume. SocialPilot AI optimizes for trust:

- **Exact-version approval.** A human approves a specific text, image, audience, and destination. Any change invalidates the approval.
- **Source-backed drafts.** Every factual claim in a draft traces to a checked source, with publication date and limitations recorded.
- **Claim-risk review.** Industry-specific forbidden claims (for pets: disease treatment/prevention claims, fake veterinarian endorsements, absolute superlatives) are screened before a draft ever reaches the owner.
- **Honest status.** A simulated or failed publish is reported as exactly that. Publishing success requires a real post record and a read-back check against the approved version.
- **No credential handling.** The system never asks the owner for account passwords or full access credentials; publishing goes through the platform's official authorization flow.

## How it works

```
Trend research → Topic selection → Brand-fit analysis → Copywriting
→ Creative planning → Fact & claim review → Human approval
→ Publish (approved version only) → Record & read-back verification
```

Post lifecycle states: `draft → pending review → approved → scheduled → published`, with `returned for revision` and `publish failed` as explicit states. Editing an approved post sends it back to `pending review`. A daily research-and-draft job can run on a schedule, but it only produces drafts — it never auto-publishes.

The dashboard (built as a persistent web app) has seven pages: daily overview, trend radar, AI creation center, content review center, content calendar, publication records, and brand settings. It is designed for business owners with no programming or AI background, in Taiwan Traditional Chinese (Asia/Taipei).

## Repository structure

```
knowledge/   Brand knowledge base (8 files) — everything brand-specific lives here
specs/       Operating specs (9 files) — the reusable workflow and safety rules
examples/    Sample post drafts produced under these rules
```

- `knowledge/` — BRAND, COMPANY, PRODUCTS, AUDIENCE, CONTENT_STYLE, APPROVED_CLAIMS, FORBIDDEN_CLAIMS, SOURCES
- `specs/` — SYSTEM, WORKFLOW, RESEARCH, STRATEGY, COPYWRITER, CREATIVE, REVIEWER, PUBLISHER, SAFETY

## Adapting it to another industry

The core design decision is the split between **specs** (reusable) and **knowledge** (brand-specific):

1. Keep `specs/` as-is. The research → draft → review → approve → publish pipeline and its safety rules are industry-agnostic.
2. Rewrite the eight files in `knowledge/` for the new brand: positioning, audience, products, content style, which claims are approved, which are forbidden, and which sources are trusted.
3. The claim files are where industries differ most. A pet brand must never claim disease treatment; a health brand must never claim to prevent dementia; a finance brand must never promise returns. Encoding those rules in `FORBIDDEN_CLAIMS.md` and checking every draft against them is what makes the system safe to delegate to.

This same system was first demonstrated with a silver-age health brand; swapping only the knowledge base re-targeted it to pet care, which is the point of the architecture.

## Status

MVP V0.1. Facebook Page publishing has been verified end to end through the official authorization flow, gated by human approval of the exact version, with post-publish read-back. Instagram and YouTube are reserved interfaces and are shown as not connected until verified. The daily research job exists but stays disabled until the owner confirms the schedule.

## License

Portfolio / demonstration project. Brand and product content in `knowledge/` and `examples/` is illustrative.
