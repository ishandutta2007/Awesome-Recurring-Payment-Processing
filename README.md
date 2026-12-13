# Awesome-Recurring-Payment-Processing

# Top Recurring Payment Processing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Subscription Billing, Dunning Management & Self-Hosted Billing Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Recurring Payment Processing**. These tools automate the billing lifecycle—tokenizing payment methods, charging on schedule, retrying failed payments, and handling proration, trials, and cancellations—so subscription businesses can collect revenue without manual intervention.

**Examples** include Stripe Billing, GoCardless, Chargebee, Recurly, Zuora, Paddle, PayPal Subscriptions, Square Subscriptions, Authorize.net ARB, Adyen, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **small but genuine open-source presence**, though no project matches the full billing orchestration depth of Chargebee or Zuora. **Larz** is a dependency-free Python framework where subscriptions and metering are first-class primitives, with a provider-agnostic design supporting Stripe, Paddle, and others . **Billable** is a detachable billing engine for Django with an immutable transaction ledger and FIFO quota consumption . **Member-console** is a self-hosted membership and billing console built on Stripe with OIDC and Temporal . The gap versus SaaS is dunning sophistication, tax compliance, and revenue recognition—open-source tools provide the billing primitives, not the finance-grade automation.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Billing](https://stripe.com/billing)**  
  Billing engine with subscriptions, trials, coupons, proration, metered usage, and dunning management that automatically retries failed cards at optimal intervals. Tokenizes payment details and handles PCI DSS compliance . The most developer-friendly entry point; you remain merchant of record and own tax compliance.

- **[Chargebee](https://www.chargebee.com/)**  
  Subscription management platform with plan hierarchies, add-ons, coupons, customer portals, and built-in revenue recognition (ASC 606/IFRS 15). Pricing starts around $599/month, scaling significantly at higher revenue tiers . Deeper out-of-the-box billing logic than Stripe, popular with mid-market SaaS.

- **[Recurly](https://recurly.com/)**  
  Subscription billing focused on reducing involuntary churn through ML-driven dunning that optimizes retry timing and messaging. Pricing from ~$249/month . Strong for consumer subscriptions, media, and B2C SaaS with high card failure rates.

- **[Zuora](https://www.zuora.com/)**  
  Enterprise standard for subscription billing, handling subscription, usage, hybrid, and consumption models with deep ERP integrations and revenue recognition. Typically $20,000+/year with 3–9 month implementation . Overkill below ~$10M ARR.

- **[Paddle](https://www.paddle.com/)**  
  Merchant of record (MoR) model at 5% + $0.50 per transaction, handling payment processing, global VAT/sales tax registration and filing, fraud, and chargebacks. Higher per-transaction fee but eliminates tax compliance overhead for international SaaS .

- **[GoCardless](https://gocardless.com/)**  
  Account-to-account payments specializing in Direct Debit (Bacs, SEPA, ACH) and open banking. Mandates authorize recurring collection directly from bank accounts; supports subscriptions, instalments, and pay-by-bank . Strong for UK/EU recurring collections without card fees.

- **[PayPal Subscriptions](https://www.paypal.com/)**  
  Subscription billing integrated into PayPal's wallet ecosystem; simpler feature set than dedicated billing engines but useful for businesses already accepting PayPal.

- **[Square Subscriptions](https://squareup.com/)**  
  Recurring billing within Square's payments ecosystem; suited for small businesses using Square POS and invoicing.

- **[Authorize.net ARB](https://www.authorize.net/)**  
  Automated Recurring Billing for Authorize.net merchants; established gateway with basic subscription scheduling.

- **[Adyen](https://www.adyen.com/)**  
  Enterprise payment platform with recurring payment capabilities; often paired with a dedicated billing engine rather than used standalone.

## Open-Source GitHub Projects

- **[Larz](https://pypi.org/project/larz/)**  
  Dependency-free Python web framework (MIT) where payments, paywalls, subscriptions, trials, and usage-metering are **first-class primitives**. Decorators like `@app.paid("$9/mo", trial_days=7)` and `@app.metered("$0.02/call")` handle entitlement checks automatically. Provider-agnostic (Stripe, Paddle, Lemon Squeezy, PayPal, Crypto) via stdlib `urllib`—no SDKs. Includes dunning, coupons, credit packs, invoices, customer portal, and MRR/ARR/churn analytics. Runs entirely on your infrastructure with no telemetry . **Caveat**: v1.0.0 is "real and tested but not yet production-hardened" (WSGI dev server, in-memory rate limiting) .

- **[Billable](https://pypi.org/project/billable/)**  
  Detachable billing engine for Django (PyPI). Provides an immutable transaction ledger (Credit/Debit), offer system with expiration, FIFO quota consumption, idempotency protection, and REST API via Django Ninja. Designed to abstract monetization logic from business logic—no foreign keys to your models, uses metadata instead. Includes admin UI and fraud prevention via identity hashing . **Scope**: Rights management and accounting layer, not a full subscription billing engine with dunning or payment gateway orchestration.

- **[Member-console](https://pkg.go.dev/git.coopcloud.tech/wiki-cafe/member-console)**  
  Self-hosted membership and billing console (AGPL-3.0) for organizations offering paid hosted services. Uses **Stripe as the billing execution engine** (mirrors products, prices, customers, subscriptions via webhooks; never holds card data). Features OIDC authentication, entitlement resolution to numeric limits, plan ladders for upgrades/downgrades, and integrations for Discourse and FedWiki. Built with HTMX, PostgreSQL, Valkey, and Temporal . **Caveat**: "Feature-complete for first service tiers, but not yet a hardened, turnkey deployment" .

### Additional Strong Open-Source Options

- **GitHub topic: recurring-billing** — 84 public repositories matching the topic, including subscription-first commerce for physical goods (TypeScript), open-source usage-based and AI billing with plans/metering/prepaid credits on your own gateway, and a Laravel billing engine with subscriptions/proration/usage metering . Quality and maturity vary widely.
- **GitHub topic: recurring-payments** — 97 public repositories including non-custodial stablecoin subscription contracts and agentic revenue-recovery control planes . Mostly experimental or niche; not general-purpose billing engines.

**Frameworks for building custom systems**: For a **Python-based subscription app**, **Larz** provides the most complete primitive set—subscriptions, metering, dunning, and analytics in a zero-dependency package—but treat v1.0.0 as a development-stage foundation, not production-hardened . For a **Django application needing an accounting layer** without full billing orchestration, **Billable** provides an immutable ledger and quota system . For a **self-hosted membership platform built on Stripe**, **member-console** demonstrates the webhook-mirroring pattern with OIDC and entitlement resolution . None of these replace Chargebee's revenue recognition, Recurly's ML dunning, or Paddle's merchant-of-record tax handling.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Billing engines vs. merchant of record**: Chargebee, Recurly, Stripe Billing, and Zuora are **billing engines**—you still pay a payment processor (~2.9% + $0.30) and own tax compliance. Paddle is a **merchant of record**—the 5% + $0.50 rate includes processing and global tax handling. The headline rates are not directly comparable .
- **Open-source billing is early-stage**: Larz is v1.0.0 and explicitly "not yet production-hardened" . Billable is a Django accounting layer, not a full billing platform . Member-console is "not yet a hardened, turnkey deployment" . Evaluate maturity against your risk tolerance.
- **Dunning depth varies significantly**: Recurly's ML-driven retry optimization and Chargebee's built-in dunning are commercial differentiators that open-source tools approximate but do not match .
- **Tax compliance is not solved by open-source billing primitives**: VAT/sales tax registration and filing require either a merchant-of-record (Paddle) or a dedicated tax service; Larz, Billable, and member-console do not handle this.

---

**Made for SaaS founders, finance teams, and developers evaluating subscription billing infrastructure.**  
Let's be honest about the gap between SaaS billing orchestration and open-source primitives.
