---
api_specs:
- filename: qa-wolf-ci-api-openapi.yml
  format: yaml
  label: QA Wolf CI API
  slug: qa-wolf-ci-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qa-wolf/openapi/qa-wolf-ci-api-openapi.yml
- filename: qa-wolf-webhooks-api-openapi.yml
  format: yaml
  label: QA Wolf Webhooks API
  slug: qa-wolf-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qa-wolf/openapi/qa-wolf-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qawolf.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Mar 14 06:55:14 2027 GMT
  host: www.qawolf.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 21:27:00 2027 GMT
  host: docs.qawolf.com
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
- cert_expires: Mar  1 08:33:19 2027 GMT
  host: app.qawolf.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: QA Wolf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QA Wolf, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: QA Wolf
provider_slug: qa-wolf
slug: qa-wolf-domain-security
source_filename: qa-wolf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qawolf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 06:55:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.qawolf.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 21:27:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.qawolf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 08:33:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qawolf.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qa-wolf/security/qa-wolf-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Developer Tools
- Testing
- Test Automation
- QA
- CI/CD
- Playwright
---
