---
api_specs:
- filename: venueauthority-audit-exports-api-openapi.yml
  format: yaml
  label: Venue Authority Audit Exports API
  slug: venueauthority-audit-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venueauthority/openapi/venueauthority-audit-exports-api-openapi.yml
- filename: venueauthority-coverage-api-openapi.yml
  format: yaml
  label: Venue Authority Coverage API
  slug: venueauthority-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venueauthority/openapi/venueauthority-coverage-api-openapi.yml
- filename: venueauthority-webhooks-api-openapi.yml
  format: yaml
  label: Venue Authority Webhooks API
  slug: venueauthority-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venueauthority/openapi/venueauthority-webhooks-api-openapi.yml
- filename: venueauthority-facilities-api-openapi.yml
  format: yaml
  label: Venue Authority Facilities API
  slug: venueauthority-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venueauthority/openapi/venueauthority-facilities-api-openapi.yml
- filename: venueauthority-portfolios-api-openapi.yml
  format: yaml
  label: Venue Authority Portfolios API
  slug: venueauthority-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venueauthority/openapi/venueauthority-portfolios-api-openapi.yml
- filename: venueauthority-resolve-api-openapi.yml
  format: yaml
  label: Venue Authority Resolve API
  slug: venueauthority-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venueauthority/openapi/venueauthority-resolve-api-openapi.yml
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
  domain: venueauthority.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 19:57:27 2027 GMT
  host: venueauthority.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Venue Authority Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Venue Authority, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Venue Authority
provider_slug: venueauthority
slug: venueauthority-domain-security
source_filename: venueauthority-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: venueauthority.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 19:57:27 2027 GMT\n  hsts: null\ndomains:\n- domain: venueauthority.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/venueauthority/security/venueauthority-domain-security.yml
summary_line: TLSv1.3
tags:
- Food Service
- facility verification
- Merchant Onboarding
- regulator records
- Monitoring
- KYB
- Payment Facilitators
- Marketplace
- restaurant platforms
---
