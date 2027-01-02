---
api_specs:
- filename: beehero-audio-api-openapi.yml
  format: yaml
  label: BeeHero Audio API
  slug: beehero-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beehero/openapi/beehero-audio-api-openapi.yml
- filename: beehero-auth-api-openapi.yml
  format: yaml
  label: BeeHero Auth API
  slug: beehero-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beehero/openapi/beehero-auth-api-openapi.yml
- filename: beehero-gateways-api-openapi.yml
  format: yaml
  label: BeeHero Gateways API
  slug: beehero-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beehero/openapi/beehero-gateways-api-openapi.yml
- filename: beehero-sensors-api-openapi.yml
  format: yaml
  label: BeeHero Sensors API
  slug: beehero-sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beehero/openapi/beehero-sensors-api-openapi.yml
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
  domain: beehero.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - openai
hosts:
- cert_expires: Feb  9 23:07:39 2027 GMT
  host: www.beehero.io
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
- cert_expires: Apr  8 07:57:39 2027 GMT
  host: docs.beehero.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: backend.beehero.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BeeHero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BeeHero, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BeeHero
provider_slug: beehero
slug: beehero-domain-security
source_filename: beehero-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.beehero.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:07:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.beehero.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 07:57:39 2027 GMT\n  hsts: false\n- host: backend.beehero.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: beehero.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - openai\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beehero/security/beehero-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agriculture
- AgTech
- Pollination
- Beekeeping
- Precision Agriculture
- IoT
- Sensors
- Environmental Data
- MCP
- Agent-Native
---
