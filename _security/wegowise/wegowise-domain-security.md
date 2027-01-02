---
api_specs:
- filename: wegowise-apartments-api-openapi.yml
  format: yaml
  label: WegoWise Apartments API
  slug: wegowise-apartments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegowise/openapi/wegowise-apartments-api-openapi.yml
- filename: wegowise-areas-api-openapi.yml
  format: yaml
  label: WegoWise Areas API
  slug: wegowise-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegowise/openapi/wegowise-areas-api-openapi.yml
- filename: wegowise-buildings-api-openapi.yml
  format: yaml
  label: WegoWise Buildings API
  slug: wegowise-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegowise/openapi/wegowise-buildings-api-openapi.yml
- filename: wegowise-developments-api-openapi.yml
  format: yaml
  label: WegoWise Developments API
  slug: wegowise-developments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegowise/openapi/wegowise-developments-api-openapi.yml
- filename: wegowise-meters-api-openapi.yml
  format: yaml
  label: WegoWise Meters API
  slug: wegowise-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegowise/openapi/wegowise-meters-api-openapi.yml
- filename: wegowise-usage-data-api-openapi.yml
  format: yaml
  label: WegoWise Usage Data API
  slug: wegowise-usage-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegowise/openapi/wegowise-usage-data-api-openapi.yml
- filename: wegowise-utility-companies-api-openapi.yml
  format: yaml
  label: WegoWise Utility Companies API
  slug: wegowise-utility-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegowise/openapi/wegowise-utility-companies-api-openapi.yml
- filename: wegowise-utility-logins-api-openapi.yml
  format: yaml
  label: WegoWise Utility Logins API
  slug: wegowise-utility-logins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegowise/openapi/wegowise-utility-logins-api-openapi.yml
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
  domain: wegowise.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - miro
  - slack
hosts:
- cert_expires: May  4 23:59:59 2027 GMT
  host: www.wegowise.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WegoWise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WegoWise, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: WegoWise
provider_slug: wegowise
slug: wegowise-domain-security
source_filename: wegowise-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wegowise.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: wegowise.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - miro\n  - slack\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wegowise/security/wegowise-domain-security.yml
summary_line: TLSv1.2
tags:
- Benchmarking
- Building Energy
- Energy Efficiency
- Multifamily
- Property Management
- Utility Data
---
