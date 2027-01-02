---
api_specs:
- filename: notepad-page-agent-tokens-api-openapi.yml
  format: yaml
  label: notepad.page Agent Tokens API
  slug: notepad-page-agent-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notepad-page/openapi/notepad-page-agent-tokens-api-openapi.yml
- filename: notepad-page-discovery-api-openapi.yml
  format: yaml
  label: notepad.page Discovery API
  slug: notepad-page-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notepad-page/openapi/notepad-page-discovery-api-openapi.yml
- filename: notepad-page-memory-api-openapi.yml
  format: yaml
  label: notepad.page Memory API
  slug: notepad-page-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notepad-page/openapi/notepad-page-memory-api-openapi.yml
- filename: notepad-page-pages-api-openapi.yml
  format: yaml
  label: notepad.page Pages API
  slug: notepad-page-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notepad-page/openapi/notepad-page-pages-api-openapi.yml
- filename: notepad-page-safety-api-openapi.yml
  format: yaml
  label: notepad.page Safety API
  slug: notepad-page-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notepad-page/openapi/notepad-page-safety-api-openapi.yml
- filename: notepad-page-sharing-api-openapi.yml
  format: yaml
  label: notepad.page Sharing API
  slug: notepad-page-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notepad-page/openapi/notepad-page-sharing-api-openapi.yml
- filename: notepad-page-waitlist-api-openapi.yml
  format: yaml
  label: notepad.page Waitlist API
  slug: notepad-page-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notepad-page/openapi/notepad-page-waitlist-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: mcp.notepad.page
    published: true
  dnssec: true
  dnssec_validated: true
  domain: notepad.page
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 05:39:46 2027 GMT
  host: notepad.page
  hsts: true
  hsts_max_age: 86400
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
- cert_expires: Feb  2 05:39:46 2027 GMT
  host: api.notepad.page
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: notepad.page Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for notepad.page, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: notepad.page
provider_slug: notepad-page
slug: notepad-page-domain-security
source_filename: notepad-page-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: notepad.page\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:39:46 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: api.notepad.page\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:39:46 2027 GMT\n  hsts: null\ndomains:\n- domain: notepad.page\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.notepad.page\n      alpn:\n  \
  \    - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/notepad-page/security/notepad-page-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Visual-Page-Builder
- Privacy
- Free Tier
- Software-as-a-Service
---
