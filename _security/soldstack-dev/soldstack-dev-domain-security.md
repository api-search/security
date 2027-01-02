---
api_specs:
- filename: soldstack-dev-comps-api-openapi.yml
  format: yaml
  label: SoldStack Comps API
  slug: soldstack-dev-comps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldstack-dev/openapi/soldstack-dev-comps-api-openapi.yml
- filename: soldstack-dev-values-api-openapi.yml
  format: yaml
  label: SoldStack Values API
  slug: soldstack-dev-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldstack-dev/openapi/soldstack-dev-values-api-openapi.yml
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
  domain: soldstack.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 23:27:03 2027 GMT
  host: soldstack.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SoldStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SoldStack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SoldStack
provider_slug: soldstack-dev
slug: soldstack-dev-domain-security
source_filename: soldstack-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soldstack.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:27:03 2027 GMT\n  hsts: null\ndomains:\n- domain: soldstack.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soldstack-dev/security/soldstack-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Marketplace
- Fashion
- Resale
- Data
---
