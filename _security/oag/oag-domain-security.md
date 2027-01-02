---
api_specs:
- filename: oag-alerts-api-openapi.yml
  format: yaml
  label: OAG Alerts API
  slug: oag-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oag/openapi/oag-alerts-api-openapi.yml
- filename: oag-flight-connections-api-openapi.yml
  format: yaml
  label: OAG Flight Connections API
  slug: oag-flight-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oag/openapi/oag-flight-connections-api-openapi.yml
- filename: oag-flight-info-alerts-api-openapi.yml
  format: yaml
  label: OAG Flight Info Alerts API
  slug: oag-flight-info-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oag/openapi/oag-flight-info-alerts-api-openapi.yml
- filename: oag-flight-instances-api-openapi.yml
  format: yaml
  label: OAG Flight Instances API
  slug: oag-flight-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oag/openapi/oag-flight-instances-api-openapi.yml
- filename: oag-flights-api-openapi.yml
  format: yaml
  label: OAG Flights API
  slug: oag-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oag/openapi/oag-flights-api-openapi.yml
- filename: oag-locations-api-openapi.yml
  format: yaml
  label: OAG Locations API
  slug: oag-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oag/openapi/oag-locations-api-openapi.yml
- filename: oag-oag-api-api-openapi.yml
  format: yaml
  label: OAG OAG API
  slug: oag-oag-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oag/openapi/oag-oag-api-api-openapi.yml
- filename: oag-profile-api-openapi.yml
  format: yaml
  label: OAG Profile API
  slug: oag-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oag/openapi/oag-profile-api-openapi.yml
- filename: oag-status-api-openapi.yml
  format: yaml
  label: OAG Status API
  slug: oag-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oag/openapi/oag-status-api-openapi.yml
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
  domain: oag.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - microsoft
  - openai
hosts:
- cert_expires: Feb 22 00:10:43 2027 GMT
  host: www.oag.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: developers.oag.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: api.oag.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OAG Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OAG, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OAG
provider_slug: oag
slug: oag-domain-security
source_filename: oag-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.oag.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 00:10:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.oag.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: false\n- host: api.oag.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: oag.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - microsoft\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oag/security/oag-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Aviation
- Data
- Analytics
- Travel
---
