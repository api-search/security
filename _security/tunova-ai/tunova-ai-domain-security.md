---
api_specs:
- filename: tunova-ai-generation-api-openapi.yml
  format: yaml
  label: tunova-ai Generation API
  slug: tunova-ai-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunova-ai/openapi/tunova-ai-generation-api-openapi.yml
- filename: tunova-ai-jobs-api-openapi.yml
  format: yaml
  label: tunova-ai Jobs API
  slug: tunova-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunova-ai/openapi/tunova-ai-jobs-api-openapi.yml
- filename: tunova-ai-utility-api-openapi.yml
  format: yaml
  label: tunova-ai Utility API
  slug: tunova-ai-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunova-ai/openapi/tunova-ai-utility-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tunova.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 12:14:28 2027 GMT
  host: tunova.ai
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
- cert_expires: Mar  7 12:14:28 2027 GMT
  host: api.tunova.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: tunova-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tunova-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: tunova-ai
provider_slug: tunova-ai
slug: tunova-ai-domain-security
source_filename: tunova-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tunova.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 12:14:28 2027 GMT\n  hsts: false\n- host: api.tunova.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 12:14:28 2027 GMT\n  hsts: false\ndomains:\n- domain: tunova.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tunova-ai/security/tunova-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Music
- Audio
- Suno
- TokenizedAPI
- REST
- MCP
---
