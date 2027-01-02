---
api_specs:
- filename: lexion-openapi.yml
  format: yaml
  label: Lexion Contract Repository
  slug: contract-repository
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexion/openapi/_original/lexion-openapi.yml
- filename: lexion-openapi.yml
  format: yaml
  label: Lexion Extraction & Insights
  slug: extraction-insights
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexion/openapi/_original/lexion-openapi.yml
- filename: lexion-openapi.yml
  format: yaml
  label: Lexion Workflows
  slug: workflows
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexion/openapi/_original/lexion-openapi.yml
- filename: lexion-openapi.yml
  format: yaml
  label: Lexion Integrations
  slug: integrations
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexion/openapi/_original/lexion-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lexion.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
hosts:
- cert_expires: Jan 25 04:10:24 2027 GMT
  host: www.lexion.ai
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lexion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lexion, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lexion
provider_slug: lexion
slug: lexion-domain-security
source_filename: lexion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lexion.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 04:10:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lexion.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lexion/security/lexion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Contract Management
- Contract Lifecycle Management
- Artificial Intelligence
- Legal Tech
- Document Extraction
- Workflows
---
