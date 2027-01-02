---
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
  domain: healthengine.com.au
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - docusign
  - google
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: healthengine.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 00:23:06 2027 GMT
  host: practices.healthengine.com.au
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HealthEngine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HealthEngine, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HealthEngine
provider_slug: healthengine
slug: healthengine-domain-security
source_filename: healthengine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: healthengine.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: null\n- host: practices.healthengine.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 00:23:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: healthengine.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/healthengine/security/healthengine-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Australia
- Patient Engagement
- Appointment Booking
- Scheduling
- Telehealth
- Practice Management
- Digital Health
- Healthcare Marketplace
- Interoperability
---
