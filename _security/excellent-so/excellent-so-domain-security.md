---
api_specs:
- filename: excellent-so-openapi-generated.yml
  format: yaml
  label: Excellent API
  slug: excellent-so-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/excellent-so/openapi/_ae-authored/excellent-so-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: excellent.so
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 11:26:35 2027 GMT
  host: excellent.so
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
name: Excellent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Excellent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Excellent
provider_slug: excellent-so
slug: excellent-so-domain-security
source_filename: excellent-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: excellent.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 11:26:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: excellent.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/excellent-so/security/excellent-so-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Team Memory
- Mac
- Linux
- Security
- Pricing
---
