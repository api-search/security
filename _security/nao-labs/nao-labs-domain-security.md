---
api_specs:
- filename: nao-labs-openapi-generated.yml
  format: yaml
  label: nao Labs API
  slug: nao-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nao-labs/openapi/_ae-authored/nao-labs-openapi-generated.yml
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
  domain: getnao.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Dec 27 06:40:07 2026 GMT
  host: getnao.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: nao Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for nao Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: nao Labs
provider_slug: nao-labs
slug: nao-labs-domain-security
source_filename: nao-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getnao.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 06:40:07 2026 GMT\n  hsts: false\ndomains:\n- domain: getnao.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nao-labs/security/nao-labs-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Analytics
- Open Source
- Agentic BI
- Data Platform
- Cloud
---
