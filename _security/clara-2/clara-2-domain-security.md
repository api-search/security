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
  domain: askclara.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - notion
  - openai
  - slack
hosts:
- cert_expires: Feb  9 01:44:03 2027 GMT
  host: askclara.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Clara 2 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clara 2, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Clara 2
provider_slug: clara-2
slug: clara-2-domain-security
source_filename: clara-2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: askclara.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 01:44:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: askclara.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - notion\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clara-2/security/clara-2-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Primary Care
- Telehealth
- Artificial Intelligence
- Longevity
- Digital Health
- HIPAA
- Y Combinator
---
