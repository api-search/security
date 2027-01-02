---
api_specs:
- filename: stillwind-ai-api-openapi.yml
  format: yaml
  label: Stillwind AI API
  slug: stillwind-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stillwind/openapi/stillwind-ai-api-openapi.yml
- filename: stillwind-basic-api-openapi.yml
  format: yaml
  label: Stillwind Basic API
  slug: stillwind-basic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stillwind/openapi/stillwind-basic-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: stillwind.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 18 10:25:58 2027 GMT
  host: stillwind.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stillwind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stillwind, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Stillwind
provider_slug: stillwind
slug: stillwind-domain-security
source_filename: stillwind-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stillwind.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:25:58 2027 GMT\n  hsts: false\ndomains:\n- domain: stillwind.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stillwind/security/stillwind-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Electronics
- PCB Design
- Electronic Components
- EDA
- Search
- Artificial Intelligence
---
