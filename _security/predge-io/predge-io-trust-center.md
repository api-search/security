---
api_specs:
- filename: predge-io-polymarket-api-openapi.yml
  format: yaml
  label: Predge Polymarket API
  slug: predge-io-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-polymarket-api-openapi.yml
- filename: predge-io-prediction-markets-api-openapi.yml
  format: yaml
  label: Predge Prediction Markets API
  slug: predge-io-prediction-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-prediction-markets-api-openapi.yml
- filename: predge-io-settlement-risk-api-openapi.yml
  format: yaml
  label: Predge Settlement Risk API
  slug: predge-io-settlement-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-settlement-risk-api-openapi.yml
- filename: predge-io-sports-api-openapi.yml
  format: yaml
  label: Predge Sports API
  slug: predge-io-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-sports-api-openapi.yml
- filename: predge-io-verdict-api-openapi.yml
  format: yaml
  label: Predge Verdict API
  slug: predge-io-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-verdict-api-openapi.yml
certification_count: 0
certifications: []
description: ''
kind: trust-center
layout: security
name: Predge Trust Center
name_suffix: Trust Center
overview: Predge maintains a public trust center covering its security and compliance posture.
provider_name: Predge
provider_slug: predge-io
slug: predge-io-trust-center
source_filename: predge-io-trust-center.yml
source_heading: Trust Center
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nprobe: true\nsource: https://predge.io/trust\nurl: https://predge.io/trust\nplatform: self-hosted-or-unknown\ncompany: Predge\ncertifications: []\ncertifications_previously_read:\n- SOC 2\n- ISO 27001\nnote: 'Self-published trust page (owner, sub-processors, keys, contracts and audits, backups, gaps with target dates). It names SOC 2 and ISO 27001 only to disclaim them: \"We cannot prove today: SOC 2, ISO 27001, an external pentest...\"; G13 SOC 2 has no date committed and G14 ISO 27001 is not planned for 2026. The earlier probe recorded them as certifications by keyword; that was wrong and is corrected here.'\nsubprocessors:\n- name: Railway\n  purpose: Hosts the API, Postgres, Redis and bot services\n- name: Vercel\n  purpose: predge.io web app, Vercel Analytics, Speed Insights\n- name: Zoho Mail (EU)\n  purpose: hello@predge.io mailbox\n- name: Name.com\n  purpose: DNS\n- name: Privy\n  purpose: Sign-in (email, wallet)\n- name:\
  \ Paddle\n  purpose: Card checkout\n- name: NOWPayments\n  purpose: Crypto checkout\n- name: Telegram\n  purpose: Bot and Desk alert delivery\n- name: PostHog (conditional)\n  purpose: Web analytics, only when its key is set\n- name: Sentry (conditional)\n  purpose: Error reporting (web and API), only when its DSN is set\n- name: Cloudflare Turnstile (conditional)\n  purpose: Signup bot check, only when its secret is set\n- name: x402 facilitators (conditional)\n  purpose: Verify and settle paid calls\n- name: Public RPC (conditional)\n  purpose: Polygon reads for settlement risk; Arc and Monad RPC\n- name: Polymarket APIs\n  purpose: Data sources. No customer data is processed.\n- name: Anthropic (conditional)\n  purpose: Optional one-sentence AI comment on Pro-tier whale alerts\n- name: GitHub, npm\n  purpose: Source code and packages. No customer data by design.\nexternal_review: External pre-audit scan (Olympix) done on v2 contracts; full audit planned with no date committed; no penetration\
  \ test or bug bounty yet.\nsubprocessor_count: 16\n"
source_yaml_url: https://artifacts.apis.io/predge-io/security/predge-io-trust-center.yml
summary_line: trust center published
tags:
- Company
- AI Agents
- Payments
- x402
- Prediction Markets
- Polymarket
- Attestation
- Disputes
- Blockchain
- MCP
trust_url: https://predge.io/trust
---
