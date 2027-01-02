---
api_specs:
- filename: starsling-openapi-generated.yml
  format: yaml
  label: StarSling API
  slug: starsling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsling/openapi/_ae-authored/starsling-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: starsling.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 23:16:10 2027 GMT
  host: starsling.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StarSling Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StarSling, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: StarSling
provider_slug: starsling
slug: starsling-domain-security
source_filename: starsling-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: starsling.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:16:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: starsling.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/starsling/security/starsling-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CI/CD
- GitHub Actions
- Continuous Integration
- Runners
- DevOps
- Developer Tools
- AI Agents
---
