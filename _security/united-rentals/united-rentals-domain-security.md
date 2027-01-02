---
api_specs:
- filename: united-rentals-equipment-api-openapi.yml
  format: yaml
  label: United Rentals Equipment API
  slug: united-rentals-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-rentals/openapi/united-rentals-equipment-api-openapi.yml
- filename: united-rentals-fleet-api-openapi.yml
  format: yaml
  label: United Rentals Fleet API
  slug: united-rentals-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-rentals/openapi/united-rentals-fleet-api-openapi.yml
- filename: united-rentals-invoices-api-openapi.yml
  format: yaml
  label: United Rentals Invoices API
  slug: united-rentals-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-rentals/openapi/united-rentals-invoices-api-openapi.yml
- filename: united-rentals-locations-api-openapi.yml
  format: yaml
  label: United Rentals Locations API
  slug: united-rentals-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-rentals/openapi/united-rentals-locations-api-openapi.yml
- filename: united-rentals-rentals-api-openapi.yml
  format: yaml
  label: United Rentals API
  slug: united-rentals-rentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/united-rentals/openapi/united-rentals-rentals-api-openapi.yml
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
  domain: unitedrentals.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - cisco
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar  3 04:44:44 2027 GMT
  host: www.unitedrentals.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.unitedrentals.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: United Rentals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for United Rentals, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: United Rentals
provider_slug: united-rentals
slug: united-rentals-domain-security
source_filename: united-rentals-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unitedrentals.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 04:44:44 2027 GMT\n  hsts: null\n- host: api.unitedrentals.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: unitedrentals.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/united-rentals/security/united-rentals-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Equipment Rental
- Procurement
- Supply Chain
- Construction
- Fortune 500
---
