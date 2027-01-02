---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nymbus.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
  - openai
  - postman
hosts:
- cert_expires: Mar 15 04:38:56 2027 GMT
  host: nymbus.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nymbus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nymbus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nymbus
provider_slug: nymbus
slug: nymbus-domain-security
source_filename: nymbus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nymbus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 04:38:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nymbus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nymbus/security/nymbus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Banking
- Core Banking
- Fintech
- Financial Services
- Banking as a Service
- Digital Banking
---
