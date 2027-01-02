---
api_specs:
- filename: lastlookdata-com-openapi.json
  format: json
  label: LastLook Data API
  slug: lastlook-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastlookdata-com/openapi/lastlookdata-com-openapi.json
- filename: lastlookdata-com-bundles-api-openapi.yml
  format: yaml
  label: lastlookdata-com Bundles API
  slug: lastlookdata-com-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastlookdata-com/openapi/lastlookdata-com-bundles-api-openapi.yml
- filename: lastlookdata-com-calendar-api-openapi.yml
  format: yaml
  label: lastlookdata-com Calendar API
  slug: lastlookdata-com-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastlookdata-com/openapi/lastlookdata-com-calendar-api-openapi.yml
- filename: lastlookdata-com-derived-api-openapi.yml
  format: yaml
  label: lastlookdata-com Derived API
  slug: lastlookdata-com-derived-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastlookdata-com/openapi/lastlookdata-com-derived-api-openapi.yml
- filename: lastlookdata-com-fred-api-openapi.yml
  format: yaml
  label: lastlookdata-com FRED API
  slug: lastlookdata-com-fred-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastlookdata-com/openapi/lastlookdata-com-fred-api-openapi.yml
- filename: lastlookdata-com-free-api-openapi.yml
  format: yaml
  label: lastlookdata-com Free API
  slug: lastlookdata-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastlookdata-com/openapi/lastlookdata-com-free-api-openapi.yml
- filename: lastlookdata-com-fx-api-openapi.yml
  format: yaml
  label: lastlookdata-com FX API
  slug: lastlookdata-com-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastlookdata-com/openapi/lastlookdata-com-fx-api-openapi.yml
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
  domain: lastlookdata.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 17:23:39 2027 GMT
  host: lastlookdata.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 12:10:12 2027 GMT
  host: api.lastlookdata.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: lastlookdata-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lastlookdata-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: lastlookdata-com
provider_slug: lastlookdata-com
slug: lastlookdata-com-domain-security
source_filename: lastlookdata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lastlookdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 17:23:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lastlookdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 12:10:12 2027 GMT\n  hsts: false\ndomains:\n- domain: lastlookdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lastlookdata-com/security/lastlookdata-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Finance
- Data
- Artificial Intelligence
- Market Data
---
