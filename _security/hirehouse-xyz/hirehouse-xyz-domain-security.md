---
api_specs:
- filename: hirehouse-xyz-openapi.json
  format: json
  label: HireHouse Public Jobs API
  slug: hirehouse-public-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hirehouse-xyz/openapi/hirehouse-xyz-openapi.json
- filename: hirehouse-xyz-jobs-api-openapi.yml
  format: yaml
  label: HireHouse Jobs API
  slug: hirehouse-xyz-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hirehouse-xyz/openapi/hirehouse-xyz-jobs-api-openapi.yml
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
  domain: hirehouse.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 23 05:31:23 2027 GMT
  host: hirehouse.xyz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HireHouse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HireHouse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HireHouse
provider_slug: hirehouse-xyz
slug: hirehouse-xyz-domain-security
source_filename: hirehouse-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hirehouse.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:31:23 2027 GMT\n  hsts: false\ndomains:\n- domain: hirehouse.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hirehouse-xyz/security/hirehouse-xyz-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Job Board
- Hiring
- AI Interview
- Fast Track
- United Arab Emirates
- India
---
