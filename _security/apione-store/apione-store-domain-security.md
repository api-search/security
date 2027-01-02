---
api_specs:
- filename: apione-store-openapi-generated.yml
  format: yaml
  label: apione-store API
  slug: apione-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apione-store/openapi/_ae-authored/apione-store-openapi-generated.yml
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
  domain: apione.store
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 14:12:51 2027 GMT
  host: apione.store
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 08:30:15 2027 GMT
  host: api.apione.store
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: apione-store Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for apione-store, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: apione-store
provider_slug: apione-store
slug: apione-store-domain-security
source_filename: apione-store-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apione.store\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 14:12:51 2027 GMT\n  hsts: false\n- host: api.apione.store\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 08:30:15 2027 GMT\n  hsts: false\ndomains:\n- domain: apione.store\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apione-store/security/apione-store-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- B2B
- Data Enrichment
- Data
- GCC
- MENA
---
