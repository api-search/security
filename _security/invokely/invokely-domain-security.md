---
api_specs:
- filename: invokely-rank-api-openapi.yml
  format: yaml
  label: Invokely Rank API
  slug: invokely-rank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invokely/openapi/invokely-rank-api-openapi.yml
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
  domain: invokely.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 06:41:31 2027 GMT
  host: invokely.ai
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
name: Invokely Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Invokely, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Invokely
provider_slug: invokely
slug: invokely-domain-security
source_filename: invokely-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: invokely.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:41:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: invokely.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/invokely/security/invokely-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Statistics
- Economic Data
- Public Data
- Data API
---
