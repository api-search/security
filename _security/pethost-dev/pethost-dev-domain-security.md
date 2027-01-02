---
api_specs:
- filename: pethost-dev-openapi-generated.yml
  format: yaml
  label: Pethost API
  slug: pethost-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pethost-dev/openapi/_ae-authored/pethost-dev-openapi-generated.yml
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
      - mcp
      target: mcp.pethost.dev
    published: true
  dnssec: true
  dnssec_validated: true
  domain: pethost.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 00:01:11 2027 GMT
  host: pethost.dev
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
- cert_expires: Feb 27 22:58:02 2027 GMT
  host: console.pethost.dev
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
name: Pethost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pethost, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Pethost
provider_slug: pethost-dev
slug: pethost-dev-domain-security
source_filename: pethost-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pethost.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:01:11 2027 GMT\n  hsts: false\n- host: console.pethost.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:58:02 2027 GMT\n  hsts: false\ndomains:\n- domain: pethost.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.pethost.dev\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/pethost-dev/security/pethost-dev-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Cloud
- Hosting
- Docker
- AI Agents
- Low Cost
---
