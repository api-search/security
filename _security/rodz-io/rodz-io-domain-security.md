---
api_specs:
- filename: rodz-io-account-management-api-openapi.yml
  format: yaml
  label: Rodz Account Management API
  slug: rodz-io-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rodz-io/openapi/rodz-io-account-management-api-openapi.yml
- filename: rodz-io-enrichment-api-openapi.yml
  format: yaml
  label: Rodz Enrichment API
  slug: rodz-io-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rodz-io/openapi/rodz-io-enrichment-api-openapi.yml
- filename: rodz-io-feedback-api-openapi.yml
  format: yaml
  label: Rodz Feedback API
  slug: rodz-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rodz-io/openapi/rodz-io-feedback-api-openapi.yml
- filename: rodz-io-signals-api-openapi.yml
  format: yaml
  label: Rodz Signals API
  slug: rodz-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rodz-io/openapi/rodz-io-signals-api-openapi.yml
- filename: rodz-io-watchlists-api-openapi.yml
  format: yaml
  label: Rodz Watchlists API
  slug: rodz-io-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rodz-io/openapi/rodz-io-watchlists-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rodz.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - openai
  - stripe
hosts:
- cert_expires: Jan 20 22:10:24 2027 GMT
  host: www.rodz.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 20:26:13 2027 GMT
  host: api.rodz.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rodz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rodz, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Rodz
provider_slug: rodz-io
slug: rodz-io-domain-security
source_filename: rodz-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rodz.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 22:10:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rodz.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 20:26:13 2027 GMT\n  hsts: null\ndomains:\n- domain: rodz.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rodz-io/security/rodz-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- B2B
- Sales
- Intent Data
- Lead Enrichment
---
