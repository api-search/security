---
api_specs:
- filename: famxplor-family-travel-api-activities-api-openapi.yml
  format: yaml
  label: Famxplor Family Travel API Activities API
  slug: famxplor-family-travel-api-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famxplor-family-travel-api/openapi/famxplor-family-travel-api-activities-api-openapi.yml
- filename: famxplor-family-travel-api-nearest-activities-api-openapi.yml
  format: yaml
  label: Famxplor Family Travel API Nearest Activities API
  slug: famxplor-family-travel-api-nearest-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famxplor-family-travel-api/openapi/famxplor-family-travel-api-nearest-activities-api-openapi.yml
- filename: famxplor-family-travel-api-nearest-posts-api-openapi.yml
  format: yaml
  label: Famxplor Family Travel API Nearest Posts API
  slug: famxplor-family-travel-api-nearest-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famxplor-family-travel-api/openapi/famxplor-family-travel-api-nearest-posts-api-openapi.yml
- filename: famxplor-family-travel-api-travel-time-api-openapi.yml
  format: yaml
  label: Famxplor Family Travel API Travel Time API
  slug: famxplor-family-travel-api-travel-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famxplor-family-travel-api/openapi/famxplor-family-travel-api-travel-time-api-openapi.yml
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
  domain: famxplor.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 05:53:44 2027 GMT
  host: famxplor.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 21:09:19 2027 GMT
  host: api.famxplor.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Famxplor Family Travel API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Famxplor Family Travel API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Famxplor Family Travel API
provider_slug: famxplor-family-travel-api
slug: famxplor-family-travel-api-domain-security
source_filename: famxplor-family-travel-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: famxplor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 05:53:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.famxplor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 21:09:19 2027 GMT\n  hsts: null\ndomains:\n- domain: famxplor.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/famxplor-family-travel-api/security/famxplor-family-travel-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Activities
- Family
- Travel
- Artificial Intelligence
- MCP
---
