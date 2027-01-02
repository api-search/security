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
  domain: gretel.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - postman
  - stripe
hosts:
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: gretel.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: api.docs.gretel.ai
  https: false
  https_record:
    present: false
- host: api.gretel.ai
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gretel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gretel, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gretel
provider_slug: gretel-ai
slug: gretel-ai-domain-security
source_filename: gretel-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gretel.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: false\n- host: api.docs.gretel.ai\n  https_record:\n    present: false\n  https: false\n- host: api.gretel.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: gretel.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gretel-ai/security/gretel-ai-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Synthetic Data
- Privacy Engineering
- Tabular
- Text
- Time Series
- REST
- Python SDK
- Ai Data
---
