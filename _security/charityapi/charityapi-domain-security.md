---
api_specs:
- filename: charityapi-autocomplete-api-openapi.yml
  format: yaml
  label: CharityAPI Autocomplete API
  slug: charityapi-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charityapi/openapi/charityapi-autocomplete-api-openapi.yml
- filename: charityapi-organizations-api-openapi.yml
  format: yaml
  label: CharityAPI Organizations API
  slug: charityapi-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charityapi/openapi/charityapi-organizations-api-openapi.yml
- filename: charityapi-public-charity-check-api-openapi.yml
  format: yaml
  label: CharityAPI Public Charity Check API
  slug: charityapi-public-charity-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charityapi/openapi/charityapi-public-charity-check-api-openapi.yml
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
  domain: charityapi.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 05:06:26 2027 GMT
  host: www.charityapi.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:22:19 2027 GMT
  host: charityapi.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 01:32:20 2027 GMT
  host: api.charityapi.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CharityAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CharityAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: CharityAPI
provider_slug: charityapi
slug: charityapi-domain-security
source_filename: charityapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.charityapi.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 05:06:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: charityapi.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:22:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.charityapi.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 01:32:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: charityapi.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/charityapi/security/charityapi-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- 501c3
- Charities
- Donations
- EIN
- IRS
- Non-Profit
- Tax Compliance
- Verification
---
