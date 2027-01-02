---
api_specs:
- filename: nebulock-entities-api-openapi.yml
  format: yaml
  label: Nebulock Entities API
  slug: nebulock-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nebulock/openapi/nebulock-entities-api-openapi.yml
- filename: nebulock-findings-api-openapi.yml
  format: yaml
  label: Nebulock Findings API
  slug: nebulock-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nebulock/openapi/nebulock-findings-api-openapi.yml
- filename: nebulock-hunts-api-openapi.yml
  format: yaml
  label: Nebulock Hunts API
  slug: nebulock-hunts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nebulock/openapi/nebulock-hunts-api-openapi.yml
- filename: nebulock-rules-api-openapi.yml
  format: yaml
  label: Nebulock Rules API
  slug: nebulock-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nebulock/openapi/nebulock-rules-api-openapi.yml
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
  domain: nebulock.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
hosts:
- cert_expires: Jan 28 10:49:18 2027 GMT
  host: nebulock.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 11:37:03 2027 GMT
  host: docs.nebulock.io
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
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: api.nebulock.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nebulock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nebulock, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nebulock
provider_slug: nebulock
slug: nebulock-domain-security
source_filename: nebulock-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nebulock.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 10:49:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.nebulock.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 11:37:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nebulock.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nebulock.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nebulock/security/nebulock-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Threat Hunting
- Threat Detection
- Security Operations
- Detection Engineering
- AI Agents
- SIEM
---
