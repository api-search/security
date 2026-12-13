---
api_specs:
- filename: scrip-dev-assets-api-openapi.yml
  format: yaml
  label: Scrip Assets API
  slug: scrip-dev-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-assets-api-openapi.yml
- filename: scrip-dev-automations-api-openapi.yml
  format: yaml
  label: Scrip Automations API
  slug: scrip-dev-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-automations-api-openapi.yml
- filename: scrip-dev-events-api-openapi.yml
  format: yaml
  label: Scrip Events API
  slug: scrip-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-events-api-openapi.yml
- filename: scrip-dev-folders-api-openapi.yml
  format: yaml
  label: Scrip Folders API
  slug: scrip-dev-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-folders-api-openapi.yml
- filename: scrip-dev-fulfillment-accounts-api-openapi.yml
  format: yaml
  label: Scrip Fulfillment Accounts API
  slug: scrip-dev-fulfillment-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-fulfillment-accounts-api-openapi.yml
- filename: scrip-dev-groups-api-openapi.yml
  format: yaml
  label: Scrip Groups API
  slug: scrip-dev-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-groups-api-openapi.yml
- filename: scrip-dev-journal-entries-api-openapi.yml
  format: yaml
  label: Scrip Journal Entries API
  slug: scrip-dev-journal-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-journal-entries-api-openapi.yml
- filename: scrip-dev-participants-api-openapi.yml
  format: yaml
  label: Scrip Participants API
  slug: scrip-dev-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-participants-api-openapi.yml
- filename: scrip-dev-programs-api-openapi.yml
  format: yaml
  label: Scrip Programs API
  slug: scrip-dev-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-programs-api-openapi.yml
- filename: scrip-dev-redemptions-api-openapi.yml
  format: yaml
  label: Scrip Redemptions API
  slug: scrip-dev-redemptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-redemptions-api-openapi.yml
- filename: scrip-dev-reporting-api-openapi.yml
  format: yaml
  label: Scrip Reporting API
  slug: scrip-dev-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-reporting-api-openapi.yml
- filename: scrip-dev-reward-sources-api-openapi.yml
  format: yaml
  label: Scrip Reward Sources API
  slug: scrip-dev-reward-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-reward-sources-api-openapi.yml
- filename: scrip-dev-rewards-api-openapi.yml
  format: yaml
  label: Scrip Rewards API
  slug: scrip-dev-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-rewards-api-openapi.yml
- filename: scrip-dev-rules-api-openapi.yml
  format: yaml
  label: Scrip Rules API
  slug: scrip-dev-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-rules-api-openapi.yml
- filename: scrip-dev-tiers-api-openapi.yml
  format: yaml
  label: Scrip Tiers API
  slug: scrip-dev-tiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-tiers-api-openapi.yml
- filename: scrip-dev-transfers-api-openapi.yml
  format: yaml
  label: Scrip Transfers API
  slug: scrip-dev-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-transfers-api-openapi.yml
- filename: scrip-dev-webhook-events-api-openapi.yml
  format: yaml
  label: Scrip Webhook events API
  slug: scrip-dev-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-webhook-events-api-openapi.yml
- filename: scrip-dev-webhooks-api-openapi.yml
  format: yaml
  label: Scrip Webhooks API
  slug: scrip-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-webhooks-api-openapi.yml
- filename: scrip-dev-rulesets-api-openapi.yml
  format: yaml
  label: Scrip Rulesets API
  slug: scrip-dev-rulesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-rulesets-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: scrip.dev
  spf: true
hosts:
- cert_expires: Jan  2 01:16:22 2027 GMT
  host: scrip.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scrip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scrip, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Scrip
provider_slug: scrip-dev
slug: scrip-dev-domain-security
source_filename: scrip-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrip.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 01:16:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scrip.dev\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrip-dev/security/scrip-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Rewards
- Loyalty
- Fintech
- Platform
---
