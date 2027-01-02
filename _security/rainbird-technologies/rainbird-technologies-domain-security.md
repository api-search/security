---
api_specs:
- filename: rainbird-technologies-decisions-api-openapi.yml
  format: yaml
  label: Rainbird Technologies Decisions API
  slug: rainbird-technologies-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbird-technologies/openapi/rainbird-technologies-decisions-api-openapi.yml
- filename: rainbird-technologies-evidence-api-openapi.yml
  format: yaml
  label: Rainbird Technologies Evidence API
  slug: rainbird-technologies-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbird-technologies/openapi/rainbird-technologies-evidence-api-openapi.yml
- filename: rainbird-technologies-platform-api-openapi.yml
  format: yaml
  label: Rainbird Technologies Platform API
  slug: rainbird-technologies-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbird-technologies/openapi/rainbird-technologies-platform-api-openapi.yml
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
  domain: rainbird.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - miro
hosts:
- cert_expires: Mar  8 20:22:45 2027 GMT
  host: rainbird.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 00:52:35 2027 GMT
  host: docs.rainbird.ai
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
- cert_expires: Jan 20 21:08:35 2027 GMT
  host: api.rainbird.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rainbird Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rainbird Technologies, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rainbird Technologies
provider_slug: rainbird-technologies
slug: rainbird-technologies-domain-security
source_filename: rainbird-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rainbird.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:22:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.rainbird.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 00:52:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rainbird.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 21:08:35 2027 GMT\n  hsts: null\ndomains:\n- domain: rainbird.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rainbird-technologies/security/rainbird-technologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Decision Automation
- Knowledge Graph
- Symbolic Reasoning
- Explainable AI
- Governance
- RegTech
---
