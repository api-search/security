---
api_specs:
- filename: icontainers-bookings-api-openapi.yml
  format: yaml
  label: iContainers Bookings API
  slug: icontainers-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icontainers/openapi/icontainers-bookings-api-openapi.yml
- filename: icontainers-documents-api-openapi.yml
  format: yaml
  label: iContainers Documents API
  slug: icontainers-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icontainers/openapi/icontainers-documents-api-openapi.yml
- filename: icontainers-places-api-openapi.yml
  format: yaml
  label: iContainers Places API
  slug: icontainers-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icontainers/openapi/icontainers-places-api-openapi.yml
- filename: icontainers-quotes-api-openapi.yml
  format: yaml
  label: iContainers Quotes API
  slug: icontainers-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icontainers/openapi/icontainers-quotes-api-openapi.yml
- filename: icontainers-rates-api-openapi.yml
  format: yaml
  label: iContainers Rates API
  slug: icontainers-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icontainers/openapi/icontainers-rates-api-openapi.yml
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
  domain: icontainers.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: www.icontainers.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: developer.icontainers.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: brutus.icontainers.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: iContainers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iContainers, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: iContainers
provider_slug: icontainers
slug: icontainers-domain-security
source_filename: icontainers-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.icontainers.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.icontainers.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: false\n- host: brutus.icontainers.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: icontainers.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/icontainers/security/icontainers-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- Logistics
- Freight
- Shipping
- Ocean Freight
- Air Freight
- Supply Chain
- Customs
- Freight Quoting
- Container Shipping
- Track and Trace
---
