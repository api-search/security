---
api_specs:
- filename: 2oapi-xyz-openapi-generated.yml
  format: yaml
  label: 2O API
  slug: 2oapi-xyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2oapi-xyz/openapi/_ae-authored/2oapi-xyz-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 2oapi.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 03:44:39 2027 GMT
  host: 2oapi.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 15:35:18 2027 GMT
  host: www.2oapi.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 2O Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 2O, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 2O
provider_slug: 2oapi-xyz
slug: 2oapi-xyz-domain-security
source_filename: 2oapi-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 2oapi.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:44:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.2oapi.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:35:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: 2oapi.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/2oapi-xyz/security/2oapi-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Verification
- Human-in-the-loop
- Trust
- Agents
---
