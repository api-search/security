---
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:caarecordaware@microsoft.com"
  - 0 contactemail "caarecordaware@microsoft.com"
  - 0 issue "microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: withpi.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - slack
hosts:
- host: code.withpi.ai
  https: false
  https_record:
    present: false
- host: api.withpi.ai
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pi Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pi Labs, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pi Labs
provider_slug: pi-labs
slug: pi-labs-domain-security
source_filename: pi-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: code.withpi.ai\n  https_record:\n    present: false\n  https: false\n- host: api.withpi.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: withpi.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:caarecordaware@microsoft.com\"\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  - 0 issue \"microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pi-labs/security/pi-labs-domain-security.yml
summary_line: DMARC
tags:
- Company
- Artificial Intelligence
- Evaluation
- LLM
- Scoring
- Machine Learning
- Developer Tools
---
