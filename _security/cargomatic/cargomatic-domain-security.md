---
api_specs:
- filename: cargomatic-authorization-api-openapi.yml
  format: yaml
  label: Cargomatic Authorization API
  slug: cargomatic-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargomatic/openapi/cargomatic-authorization-api-openapi.yml
- filename: cargomatic-carrier-api-openapi.yml
  format: yaml
  label: Cargomatic Carrier API
  slug: cargomatic-carrier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargomatic/openapi/cargomatic-carrier-api-openapi.yml
- filename: cargomatic-document-api-openapi.yml
  format: yaml
  label: Cargomatic Document API
  slug: cargomatic-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargomatic/openapi/cargomatic-document-api-openapi.yml
- filename: cargomatic-shipper-api-openapi.yml
  format: yaml
  label: Cargomatic Shipper API
  slug: cargomatic-shipper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargomatic/openapi/cargomatic-shipper-api-openapi.yml
- filename: cargomatic-stops-api-openapi.yml
  format: yaml
  label: Cargomatic Stops API
  slug: cargomatic-stops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargomatic/openapi/cargomatic-stops-api-openapi.yml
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
  domain: cargomatic.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: Mar  7 16:24:15 2027 GMT
  host: cargomatic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 23 17:52:34 2027 GMT
  host: api-docs.cargomatic.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 23 17:52:34 2027 GMT
  host: api.cargomatic.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cargomatic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cargomatic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cargomatic
provider_slug: cargomatic
slug: cargomatic-domain-security
source_filename: cargomatic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cargomatic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 16:24:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-docs.cargomatic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 17:52:34 2027 GMT\n  hsts: false\n- host: api.cargomatic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 17:52:34 2027 GMT\n  hsts: null\ndomains:\n- domain: cargomatic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/cargomatic/security/cargomatic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logistics
- Freight
- Drayage
- Transportation
- Supply Chain
- Shipping
- Trucking
- Marketplace
- Intermodal
---
