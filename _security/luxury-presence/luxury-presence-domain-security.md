---
api_specs:
- filename: luxury-presence-agents-api-openapi.yml
  format: yaml
  label: Luxury Presence Agents API
  slug: luxury-presence-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxury-presence/openapi/luxury-presence-agents-api-openapi.yml
- filename: luxury-presence-media-api-openapi.yml
  format: yaml
  label: Luxury Presence Media API
  slug: luxury-presence-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxury-presence/openapi/luxury-presence-media-api-openapi.yml
- filename: luxury-presence-offices-api-openapi.yml
  format: yaml
  label: Luxury Presence Offices API
  slug: luxury-presence-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxury-presence/openapi/luxury-presence-offices-api-openapi.yml
- filename: luxury-presence-teams-api-openapi.yml
  format: yaml
  label: Luxury Presence Teams API
  slug: luxury-presence-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxury-presence/openapi/luxury-presence-teams-api-openapi.yml
- filename: luxury-presence-webhooks-api-openapi.yml
  format: yaml
  label: Luxury Presence Webhooks API
  slug: luxury-presence-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxury-presence/openapi/luxury-presence-webhooks-api-openapi.yml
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
  domain: luxurypresence.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
hosts:
- cert_expires: Mar  8 13:57:38 2027 GMT
  host: www.luxurypresence.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 18 23:05:40 2027 GMT
  host: docs.luxurypresence.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.luxurypresence.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Luxury Presence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Luxury Presence, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Luxury Presence
provider_slug: luxury-presence
slug: luxury-presence-domain-security
source_filename: luxury-presence-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.luxurypresence.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 13:57:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.luxurypresence.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:05:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.luxurypresence.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: luxurypresence.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/luxury-presence/security/luxury-presence-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Vertical Software
- Real Estate
- PropTech
- CRM
- Marketing
- Websites
- Webhook
- Lead Generation
---
