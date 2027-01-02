---
api_specs:
- filename: andel-purchases-api-openapi.yml
  format: yaml
  label: Andel Purchases API
  slug: andel-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andel/openapi/andel-purchases-api-openapi.yml
- filename: andel-webhooks-api-openapi.yml
  format: yaml
  label: Andel Webhooks API
  slug: andel-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andel/openapi/andel-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: andel.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - notion
  - openai
  - postman
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Mar  9 10:42:02 2027 GMT
  host: www.andel.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 20:06:23 2027 GMT
  host: build.andel.org
  hsts: true
  hsts_max_age: 63072000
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
- host: api.andel.org
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Andel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Andel, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Andel
provider_slug: andel
slug: andel-domain-security
source_filename: andel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.andel.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 10:42:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: build.andel.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 20:06:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.andel.org\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: andel.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  - postman\n  - slack\n  - stripe\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/andel/security/andel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Pharmacy
- Pharmacy Benefits
- Drug Pricing
- Specialty Medications
- Data Exchange
- Webhook
---
