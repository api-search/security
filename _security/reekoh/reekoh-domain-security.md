---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: autodesk.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Jul  1 00:21:46 2027 GMT
  host: intandem.autodesk.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Reekoh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reekoh, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Reekoh
provider_slug: reekoh
slug: reekoh-domain-security
source_filename: reekoh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: intandem.autodesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jul  1 00:21:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: autodesk.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reekoh/security/reekoh-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- IoT
- Integration
- Platform
- Cloud
- Autodesk
---
