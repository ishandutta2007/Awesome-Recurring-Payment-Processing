# Awesome Recurring Payment Processing 🔄💳

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Recurring-Payment-Processing?style=flat-square&logo=github&color=gold" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Recurring-Payment-Processing?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Recurring-Payment-Processing?style=flat-square&logo=github&color=red" alt="Issues"/>
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Recurring-Payment-Processing?style=flat-square&logo=github&color=green" alt="Last Commit"/>
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" alt="License"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Recurring Payment Processing Banner" width="100%">
</p>

---

## 📊 Sector Overview & Market Dynamics

The **subscription billing & recurring payments market** is estimated at **$15–20B TAM (2024)** growing at ~18% CAGR. The sector is **moderately concentrated** at the enterprise tier (Zuora, Chargebee, Stripe Billing dominate >60% of mid-market+ ARR) but **highly fragmented** in the SMB/self-serve segment where dozens of niche players (Paddle, Recurly, GoCardless, Lago, Hyperswitch) compete on pricing model, geography, and developer experience. No single "winner-take-all" dynamic has emerged due to strong switching costs, regional payment method preferences, and the bifurcation between *billing engines* (you own merchant of record) and *merchants of record* (Paddle, Lemon Squeezy handle tax/compliance).

---

## 🏢 SaaS / Hosted Platforms

*Sorted by company valuation/revenue (descending). Pricing reflects starting tier as of 2024; free-tier limits reflect the perpetual free plan or trial constraints.*

| Product | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / ARR) | Description |
|---------|------------------------|--------------------------|--------------------------------|-------------|
| **[Stripe Billing](https://stripe.com/billing)** | 0.7% + $0.30 per successful transaction (pay-as-you-go) | 10,000 free transactions/month via Stripe Shell; no monthly fee | **$65B valuation** (2024) · ~$14B revenue | Developer-first billing engine with subscriptions, trials, coupons, proration, metered usage, and ML-driven dunning. Tokenizes payment details; you remain merchant of record. |
| **[Adyen](https://www.adyen.com/)** | Custom quote (typically €0.11 + 2.8% per txn for enterprise) | 30-day sandbox trial; no perpetual free tier | **€50B+ market cap** · €1.3B revenue (2023) | Enterprise payment platform with recurring capabilities; often paired with a dedicated billing engine rather than used standalone. |
| **[PayPal Subscriptions](https://www.paypal.com/)** | 3.49% + $0.49 per transaction (US) | Standard PayPal fees apply; no separate free tier for subscriptions | **$70B+ market cap** · $29B revenue | Subscription billing integrated into PayPal's wallet ecosystem; simpler feature set than dedicated engines. |
| **[Square Subscriptions](https://squareup.com/)** | 2.9% + $0.30 per transaction + $0/mo (Square Online) | 30-day free trial on Square Online; then standard fees | **$50B+ market cap (Block)** · $7B+ revenue | Recurring billing within Square's POS & invoicing ecosystem; suited for small businesses using Square. |
| **[Zuora](https://www.zuora.com/)** | ~$20,000+/year (enterprise contracts) | Demo / sandbox only; no perpetual free tier | **~$1.5B market cap** · ~$400M ARR | Enterprise standard for subscription billing (subscription, usage, hybrid models) with deep ERP integrations & revenue recognition (ASC 606). |
| **[Chargebee](https://www.chargebee.com/)** | $599/month (Scale plan) | 14-day free trial; no perpetual free tier | **$3.5B valuation** · ~$150M ARR | Subscription management with plan hierarchies, add-ons, customer portal, built-in revenue recognition. Popular with mid-market SaaS. |
| **[GoCardless](https://gocardless.com/)** | 1% + £0.20 per transaction (UK Direct Debit) | Free for first 100 transactions/month; then standard fees | **~$2B+ valuation** · ~$100M ARR | Account-to-account payments specializing in Direct Debit (Bacs, SEPA, ACH) and open banking. Strong for UK/EU recurring without card fees. |
| **[Recurly](https://recurly.com/)** | $249/month (Core plan) | 14-day free trial; no perpetual free tier | **~$1B+ valuation** · ~$100M ARR | ML-driven dunning optimizes retry timing/messaging to reduce involuntary churn. Strong for consumer subscriptions & B2C SaaS. |
| **[Paddle](https://www.paddle.com/)** | 5% + $0.50 per transaction (Merchant of Record) | Free for first $100K revenue; then standard MoR fees | **~$1.4B valuation** · ~$50M ARR | Merchant of Record model handles global VAT/sales tax registration, filing, fraud, chargebacks. Higher per-txn fee but eliminates tax overhead. |
| **[Authorize.net ARB](https://www.authorize.net/)** | $25/month + $0.10 per transaction | 30-day free trial; no perpetual free tier | Part of **Visa ($500B+ market cap)** | Automated Recurring Billing for Authorize.net merchants; established gateway with basic subscription scheduling. |

---

## 🛠 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Each badge links to the repo's stargazers page.*

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Hyperswitch](https://github.com/juspay/hyperswitch)** | [![Stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers) | Open-source payments switch (46.7k ⭐) — unified API for 50+ payment processors, supports subscriptions, mandates, refunds, reconciliation. Built by Juspay. |
| **[Lago](https://github.com/getlago/lago)** | [![Stars](https://img.shields.io/github/stars/getlago/lago?style=social&color=white)](https://github.com/getlago/lago/stargazers) | Open-source usage-based billing engine (11k ⭐) — metering, plan management, invoicing, dunning, customer portal. Self-hosted alternative to Chargebee/Stripe Billing. |
| **[Kill Bill](https://github.com/killbill/killbill)** | [![Stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers) | Mature Java billing platform (5.9k ⭐) — subscriptions, payments, invoicing, catalog, multi-tenant, plugin architecture. Used in production at scale. |
| **[Djaodjin SaaS](https://github.com/djaodjin/djaodjin-saas)** | [![Stars](https://img.shields.io/github/stars/djaodjin/djaodjin-saas?style=social&color=white)](https://github.com/djaodjin/djaodjin-saas/stargazers) | Django-based SaaS platform (601 ⭐) — multi-tenant subscriptions, billing, RBAC, theming, Stripe/PayPal integration. |
| **[Zapier Django REST Hooks](https://github.com/zapier/django-rest-hooks)** | [![Stars](https://img.shields.io/github/stars/zapier/django-rest-hooks?style=social&color=white)](https://github.com/zapier/django-rest-hooks/stargazers) | Subscription webhook framework (543 ⭐) — REST Hooks pattern for real-time subscription event delivery. |
| **[Silver](https://github.com/silverapp/silver)** | [![Stars](https://img.shields.io/github/stars/silverapp/silver?style=social&color=white)](https://github.com/silverapp/silver/stargazers) | Django billing with immutable ledger (309 ⭐) — credits, invoices, plans, FIFO quota, idempotency, admin UI. |
| **[Django Flexible Subscriptions](https://github.com/studybuffalo/django-flexible-subscriptions)** | [![Stars](https://img.shields.io/github/stars/studybuffalo/django-flexible-subscriptions?style=social&color=white)](https://github.com/studybuffalo/django-flexible-subscriptions/stargazers) | Feature-rich Django subscription app (246 ⭐) — plans, proration, trials, coupons, dunning, Stripe/PayPal/Adyen backends. |
| **[Larz](https://github.com/larz-scripter/larzsubscription)** | [![Stars](https://img.shields.io/github/stars/larz-scripter/larzsubscription?style=social&color=white)](https://github.com/larz-scripter/larzsubscription/stargazers) | Dependency-free Python framework where subscriptions, metering, paywalls are first-class primitives (`@app.paid("$9/mo")`). Provider-agnostic via stdlib. |
| **[Django Subscription (zhaque)](https://github.com/zhaque/django-subscription)** | [![Stars](https://img.shields.io/github/stars/zhaque/django-subscription?style=social&color=white)](https://github.com/zhaque/django-subscription/stargazers) | Detachable billing engine for Django (190 ⭐) — immutable transaction ledger, offer system, FIFO quota, idempotency, Django Ninja REST API. |
| **[Django SaaS Kit](https://github.com/zhaque/django-saas-kit)** | [![Stars](https://img.shields.io/github/stars/zhaque/django-saas-kit?style=social&color=white)](https://github.com/zhaque/django-saas-kit/stargazers) | Starter kit for multi-tenant SaaS (123 ⭐) — subscriptions, teams, billing, Stripe integration, admin dashboard. |

### 🔍 Additional Strong Open-Source Options

- **GitHub topic: `recurring-billing`** — 84+ public repos including subscription-first commerce, usage-based AI billing, Laravel billing engines. Quality varies.
- **GitHub topic: `recurring-payments`** — 97+ repos including stablecoin subscription contracts, agentic revenue-recovery control planes.
- **Frameworks for custom systems**: **Larz** (Python, most complete primitives), **Billable/Silver** (Django accounting layer), **Djaodjin** (self-hosted Stripe-mirroring membership console), **Kill Bill** (Java enterprise-grade), **Lago** (modern usage-based billing).

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. **Add/edit** entries in `README.md` (follow existing table format).
3. **Include**: name, link, 1–2 sentence description, pricing, free tier, company size (for SaaS) or GitHub_Stars (for OSS).
4. **Submit PR** with a short explanation.

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Billing engines vs. merchant of record**: Chargebee, Recurly, Stripe Billing, Zuora are **billing engines** — you still pay a payment processor (~2.9% + $0.30) and own tax compliance. Paddle is a **merchant of record** — the 5% + $0.50 rate includes processing and global tax handling. Headline rates are not directly comparable.
- **Open-source billing is early-stage**: Larz v1.0.0 explicitly "not yet production-hardened". Billable/Silver are Django accounting layers, not full billing platforms. Kill Bill & Lago are the most production-ready. Evaluate maturity against your risk tolerance.
- **Dunning depth varies significantly**: Recurly's ML-driven retry optimization and Chargebee's built-in dunning are commercial differentiators that open-source tools approximate but do not match.
- **Tax compliance is not solved by open-source billing primitives**: VAT/sales tax registration and filing require either a merchant-of-record (Paddle) or a dedicated tax service.

---

## 🙏 Support

If this list helped you evaluate subscription billing infrastructure, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team or network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and comprehensive. Thank you! 💙

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Recurring-Payment-Processing&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Recurring-Payment-Processing&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Recurring-Payment-Processing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Recurring-Payment-Processing&type=date&legend=top-left)

---

*Made for SaaS founders, finance teams, and developers evaluating subscription billing infrastructure.*  
*Let's be honest about the gap between SaaS billing orchestration and open-source primitives.*
