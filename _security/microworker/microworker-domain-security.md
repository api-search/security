---
api_specs:
- filename: microworker-account-api-openapi.yml
  format: yaml
  label: Microworker Account API
  slug: microworker-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-account-api-openapi.yml
- filename: microworker-live-tasks-api-openapi.yml
  format: yaml
  label: Microworker Live tasks API
  slug: microworker-live-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-live-tasks-api-openapi.yml
- filename: microworker-money-api-openapi.yml
  format: yaml
  label: Microworker Money API
  slug: microworker-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-money-api-openapi.yml
- filename: microworker-orders-api-openapi.yml
  format: yaml
  label: Microworker Orders API
  slug: microworker-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-orders-api-openapi.yml
- filename: microworker-pricing-api-openapi.yml
  format: yaml
  label: Microworker Pricing API
  slug: microworker-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-pricing-api-openapi.yml
- filename: microworker-review-api-openapi.yml
  format: yaml
  label: Microworker Review API
  slug: microworker-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-review-api-openapi.yml
- filename: microworker-tasks-api-openapi.yml
  format: yaml
  label: Microworker Tasks API
  slug: microworker-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-tasks-api-openapi.yml
- filename: microworker-webhook-events-api-openapi.yml
  format: yaml
  label: Microworker Webhook events API
  slug: microworker-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-webhook-events-api-openapi.yml
- filename: microworker-webhooks-api-openapi.yml
  format: yaml
  label: Microworker Webhooks API
  slug: microworker-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microworker.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 14:03:16 2027 GMT
  host: microworker.app
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Microworker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microworker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Microworker
provider_slug: microworker
slug: microworker-domain-security
source_filename: microworker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: microworker.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 14:03:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: microworker.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microworker/security/microworker-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Crowdsourcing
- Data Entry
- Gig Economy
- Marketplace
- Microtasks
- Social Media Engagement
- Surveys
- Testing
- Webhook
---
