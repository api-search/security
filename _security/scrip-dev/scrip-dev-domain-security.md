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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: scrip.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 02:16:03 2027 GMT
  host: scrip.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 10 11:45:23 2027 GMT
  host: docs.scrip.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 02:16:03 2027 GMT
  host: api.scrip.dev
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Scrip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scrip, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Scrip
provider_slug: scrip-dev
slug: scrip-dev-domain-security
source_filename: scrip-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrip.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 02:16:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.scrip.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 11:45:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.scrip.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 02:16:03 2027 GMT\n  hsts: null\ndomains:\n- domain: scrip.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrip-dev/security/scrip-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Rewards
- Loyalty
- Fintech
- Platform
---
