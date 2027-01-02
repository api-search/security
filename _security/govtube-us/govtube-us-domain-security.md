---
api_specs:
- filename: govtube-us-citations-api-openapi.yml
  format: yaml
  label: GovTube Citations API
  slug: govtube-us-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govtube-us/openapi/govtube-us-citations-api-openapi.yml
- filename: govtube-us-coverage-api-openapi.yml
  format: yaml
  label: GovTube Coverage API
  slug: govtube-us-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govtube-us/openapi/govtube-us-coverage-api-openapi.yml
- filename: govtube-us-healthz-api-openapi.yml
  format: yaml
  label: GovTube Healthz API
  slug: govtube-us-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govtube-us/openapi/govtube-us-healthz-api-openapi.yml
- filename: govtube-us-search-api-openapi.yml
  format: yaml
  label: GovTube Search API
  slug: govtube-us-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govtube-us/openapi/govtube-us-search-api-openapi.yml
- filename: govtube-us-speakers-api-openapi.yml
  format: yaml
  label: GovTube Speakers API
  slug: govtube-us-speakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govtube-us/openapi/govtube-us-speakers-api-openapi.yml
- filename: govtube-us-videos-api-openapi.yml
  format: yaml
  label: GovTube Videos API
  slug: govtube-us-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govtube-us/openapi/govtube-us-videos-api-openapi.yml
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
  domain: govtube.us
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 23:14:13 2027 GMT
  host: govtube.us
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 03:08:05 2027 GMT
  host: api.govtube.us
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GovTube Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GovTube, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GovTube
provider_slug: govtube-us
slug: govtube-us-domain-security
source_filename: govtube-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: govtube.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:14:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.govtube.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 03:08:05 2027 GMT\n  hsts: null\ndomains:\n- domain: govtube.us\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/govtube-us/security/govtube-us-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Search
- Government
- Video
- Free
---
