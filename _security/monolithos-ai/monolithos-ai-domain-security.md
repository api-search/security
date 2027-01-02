---
api_specs:
- filename: monolithos-ai-openapi-generated.yml
  format: yaml
  label: Monolithos API
  slug: monolithos-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monolithos-ai/openapi/_ae-authored/monolithos-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: monolithos.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 16:02:24 2027 GMT
  host: monolithos.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 07:36:12 2027 GMT
  host: api.monolithos.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Monolithos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Monolithos, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Monolithos
provider_slug: monolithos-ai
slug: monolithos-ai-domain-security
source_filename: monolithos-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: monolithos.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:02:24 2027 GMT\n  hsts: false\n- host: api.monolithos.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 07:36:12 2027 GMT\n  hsts: false\ndomains:\n- domain: monolithos.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monolithos-ai/security/monolithos-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Personal Agent
- Enterprise Tools
- Cross-Platform
---
