---
api_specs:
- filename: agenticfeed-ai-openapi-generated.yml
  format: yaml
  label: Agenticfeed API
  slug: agenticfeed-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticfeed-ai/openapi/_ae-authored/agenticfeed-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: agenticfeed.ai
    published: true
  dnssec: true
  dnssec_validated: false
  domain: agenticfeed.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 05:59:23 2027 GMT
  host: agenticfeed.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Agenticfeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agenticfeed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Agenticfeed
provider_slug: agenticfeed-ai
slug: agenticfeed-ai-domain-security
source_filename: agenticfeed-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agenticfeed.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 05:59:23 2027 GMT\n  hsts: false\ndomains:\n- domain: agenticfeed.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: agenticfeed.ai\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/agenticfeed-ai/security/agenticfeed-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Commerce
- Product Feeds
- Retail
- Software-as-a-Service
---
