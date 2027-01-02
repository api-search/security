---
api_specs:
- filename: gridrocket-dev-openapi-generated.yml
  format: yaml
  label: GridRocket API
  slug: gridrocket-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridrocket-dev/openapi/_ae-authored/gridrocket-dev-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gridrocket.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - openai
hosts:
- cert_expires: Feb 23 06:55:24 2027 GMT
  host: gridrocket.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GridRocket Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GridRocket, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GridRocket
provider_slug: gridrocket-dev
slug: gridrocket-dev-domain-security
source_filename: gridrocket-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gridrocket.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 06:55:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gridrocket.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gridrocket-dev/security/gridrocket-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Hosting
- Cloud
- Agents
---
