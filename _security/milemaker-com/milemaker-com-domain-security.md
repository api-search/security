---
api_specs:
- filename: milemaker-com-asset-trace-management-api-openapi.yml
  format: yaml
  label: MileMaker Asset Trace Management API
  slug: milemaker-com-asset-trace-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-asset-trace-management-api-openapi.yml
- filename: milemaker-com-avoidareas-api-openapi.yml
  format: yaml
  label: MileMaker Avoid Areas API
  slug: milemaker-com-avoidareas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-avoidareas-api-openapi.yml
- filename: milemaker-com-cached-route-plan-api-openapi.yml
  format: yaml
  label: MileMaker Cached Route Plan API
  slug: milemaker-com-cached-route-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-cached-route-plan-api-openapi.yml
- filename: milemaker-com-content-api-openapi.yml
  format: yaml
  label: MileMaker Content API
  slug: milemaker-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-content-api-openapi.yml
- filename: milemaker-com-locations-api-openapi.yml
  format: yaml
  label: MileMaker Locations API
  slug: milemaker-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-locations-api-openapi.yml
- filename: milemaker-com-route-planning-api-openapi.yml
  format: yaml
  label: MileMaker Route Planning API
  slug: milemaker-com-route-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-route-planning-api-openapi.yml
- filename: milemaker-com-route-reconstruction-api-openapi.yml
  format: yaml
  label: MileMaker Route Reconstruction API
  slug: milemaker-com-route-reconstruction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-route-reconstruction-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: milemaker.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 10 00:02:40 2027 GMT
  host: milemaker.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 16:44:48 2027 GMT
  host: api-docs.milemaker.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: api.milemaker.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MileMaker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MileMaker, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MileMaker
provider_slug: milemaker-com
slug: milemaker-com-domain-security
source_filename: milemaker-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: milemaker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:02:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.milemaker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 16:44:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.milemaker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: milemaker.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/milemaker-com/security/milemaker-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Logistics
- Transportation
- Routing
- Mileage
- Trucking
---
