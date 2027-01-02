---
api_specs:
- filename: geoclear-io-account-api-openapi.yml
  format: yaml
  label: GeoClear Account API
  slug: geoclear-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoclear-io/openapi/geoclear-io-account-api-openapi.yml
- filename: geoclear-io-address-api-openapi.yml
  format: yaml
  label: GeoClear Address API
  slug: geoclear-io-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoclear-io/openapi/geoclear-io-address-api-openapi.yml
- filename: geoclear-io-enrichment-api-openapi.yml
  format: yaml
  label: GeoClear Enrichment API
  slug: geoclear-io-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoclear-io/openapi/geoclear-io-enrichment-api-openapi.yml
- filename: geoclear-io-geography-api-openapi.yml
  format: yaml
  label: GeoClear Geography API
  slug: geoclear-io-geography-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoclear-io/openapi/geoclear-io-geography-api-openapi.yml
- filename: geoclear-io-status-api-openapi.yml
  format: yaml
  label: GeoClear Status API
  slug: geoclear-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoclear-io/openapi/geoclear-io-status-api-openapi.yml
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
  domain: geoclear.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: geoclear.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GeoClear Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GeoClear, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GeoClear
provider_slug: geoclear-io
slug: geoclear-io-domain-security
source_filename: geoclear-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geoclear.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: geoclear.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geoclear-io/security/geoclear-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Security
- Governance
- Cloud
- Enterprise
- Company
---
