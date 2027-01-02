---
api_specs:
- filename: hydro-quebec-catalog-api-openapi.yml
  format: yaml
  label: Hydro-Québec Catalog API
  slug: hydro-quebec-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydro-quebec/openapi/hydro-quebec-catalog-api-openapi.yml
- filename: hydro-quebec-dataset-api-openapi.yml
  format: yaml
  label: Hydro-Québec Dataset API
  slug: hydro-quebec-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydro-quebec/openapi/hydro-quebec-dataset-api-openapi.yml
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
  domain: hydroquebec.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - google
  - miro
  - webex
hosts:
- cert_expires: May 28 23:59:59 2027 GMT
  host: www.hydroquebec.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 02:51:51 2027 GMT
  host: donnees.hydroquebec.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hydro-Québec Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hydro-Québec, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hydro-Québec
provider_slug: hydro-quebec
slug: hydro-quebec-domain-security
source_filename: hydro-quebec-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hydroquebec.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: donnees.hydroquebec.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 02:51:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hydroquebec.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - google\n  - miro\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hydro-quebec/security/hydro-quebec-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Canada
- Utilities
- Electricity
- Grid
- Energy Markets
- Renewables
- Open Data
- Demand Response
- Carbon
---
