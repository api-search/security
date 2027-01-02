---
api_specs:
- filename: watttime-account-api-openapi.yml
  format: yaml
  label: WattTime Account API
  slug: watttime-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watttime/openapi/watttime-account-api-openapi.yml
- filename: watttime-authentication-api-openapi.yml
  format: yaml
  label: WattTime Authentication API
  slug: watttime-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watttime/openapi/watttime-authentication-api-openapi.yml
- filename: watttime-emissions-data-api-openapi.yml
  format: yaml
  label: WattTime Emissions Data API
  slug: watttime-emissions-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watttime/openapi/watttime-emissions-data-api-openapi.yml
- filename: watttime-forecasts-api-openapi.yml
  format: yaml
  label: WattTime Forecasts API
  slug: watttime-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watttime/openapi/watttime-forecasts-api-openapi.yml
- filename: watttime-grid-regions-api-openapi.yml
  format: yaml
  label: WattTime Grid Regions API
  slug: watttime-grid-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watttime/openapi/watttime-grid-regions-api-openapi.yml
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
  domain: watttime.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 05:04:44 2027 GMT
  host: www.watttime.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 05:04:44 2027 GMT
  host: watttime.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: docs.watttime.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WattTime Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WattTime, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WattTime
provider_slug: watttime
slug: watttime-domain-security
source_filename: watttime-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.watttime.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:04:44 2027 GMT\n  hsts: false\n- host: watttime.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:04:44 2027 GMT\n  hsts: false\n- host: docs.watttime.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: watttime.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/watttime/security/watttime-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Emissions
- Climate
- Carbon
- Energy
- Electric Grid
- Sustainability
- Clean Energy
---
