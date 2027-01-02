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
  dnssec: true
  dnssec_validated: false
  domain: cumuluslabs.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 10 02:01:29 2027 GMT
  host: cumuluslabs.io
  hsts: false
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
- host: docs.cumuluslabs.io
  https: false
  https_record:
    present: false
- host: api.cumuluslabs.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cumulus Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cumulus Labs, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Cumulus Labs
provider_slug: cumulus-labs
slug: cumulus-labs-domain-security
source_filename: cumulus-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cumuluslabs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:01:29 2027 GMT\n  hsts: false\n- host: docs.cumuluslabs.io\n  https_record:\n    present: false\n  https: false\n- host: api.cumuluslabs.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cumuluslabs.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cumulus-labs/security/cumulus-labs-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Inference
- LLM
- AI Infrastructure
- GPU
- Machine Learning
- Model Serving
- Fine-Tuning
- API Gateway
- Y Combinator
---
