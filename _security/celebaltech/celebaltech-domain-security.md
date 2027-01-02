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
  domain: celebaltech.com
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
  - microsoft
  - openai
hosts:
- host: celebaltech.com
  https: false
  https_record:
    present: false
- cert_expires: Dec 29 19:45:43 2026 GMT
  host: dev.celebaltech.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Celebal Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Celebal Technologies, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Celebal Technologies
provider_slug: celebaltech
slug: celebaltech-domain-security
source_filename: celebaltech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: celebaltech.com\n  https_record:\n    present: false\n  https: false\n- host: dev.celebaltech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 19:45:43 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: celebaltech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/celebaltech/security/celebaltech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consulting
- Artificial Intelligence
- Data Engineering
- Machine Learning
- Cloud
- Generative AI
- Databricks
- Microsoft Azure
- Data Science
- Data
---
