---
api_specs:
- filename: openuv-account-api-openapi.yml
  format: yaml
  label: OpenUV Account API
  slug: openuv-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openuv/openapi/openuv-account-api-openapi.yml
- filename: openuv-protection-api-openapi.yml
  format: yaml
  label: OpenUV Protection API
  slug: openuv-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openuv/openapi/openuv-protection-api-openapi.yml
- filename: openuv-uv-index-api-openapi.yml
  format: yaml
  label: OpenUV UV Index API
  slug: openuv-uv-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openuv/openapi/openuv-uv-index-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openuv.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 16 02:04:10 2027 GMT
  host: www.openuv.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 03:36:30 2027 GMT
  host: api.openuv.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenUV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenUV, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: OpenUV
provider_slug: openuv
slug: openuv-domain-security
source_filename: openuv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openuv.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 02:04:10 2027 GMT\n  hsts: false\n- host: api.openuv.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:36:30 2027 GMT\n  hsts: null\ndomains:\n- domain: openuv.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openuv/security/openuv-domain-security.yml
summary_line: TLSv1.3
tags:
- Weather
- UV Index
- Sun
- Solar
- Geolocation
- Forecast
- Public APIs
---
