---
api_specs:
- filename: scansource-availability-api-openapi.yml
  format: yaml
  label: ScanSource Availability API
  slug: scansource-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scansource/openapi/scansource-availability-api-openapi.yml
- filename: scansource-invoices-api-openapi.yml
  format: yaml
  label: ScanSource Invoices API
  slug: scansource-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scansource/openapi/scansource-invoices-api-openapi.yml
- filename: scansource-orders-api-openapi.yml
  format: yaml
  label: ScanSource Orders API
  slug: scansource-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scansource/openapi/scansource-orders-api-openapi.yml
- filename: scansource-pricing-api-openapi.yml
  format: yaml
  label: ScanSource Pricing API
  slug: scansource-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scansource/openapi/scansource-pricing-api-openapi.yml
- filename: scansource-products-api-openapi.yml
  format: yaml
  label: ScanSource Products API
  slug: scansource-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scansource/openapi/scansource-products-api-openapi.yml
- filename: scansource-shipping-api-openapi.yml
  format: yaml
  label: ScanSource Shipping API
  slug: scansource-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scansource/openapi/scansource-shipping-api-openapi.yml
- filename: scansource-tracking-api-openapi.yml
  format: yaml
  label: ScanSource Tracking API
  slug: scansource-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scansource/openapi/scansource-tracking-api-openapi.yml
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
  domain: scansource.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: May 15 23:59:59 2027 GMT
  host: www.scansource.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 15 23:59:59 2027 GMT
  host: services.scansource.com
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
name: ScanSource Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScanSource, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ScanSource
provider_slug: scansource
slug: scansource-domain-security
source_filename: scansource-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.scansource.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: services.scansource.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: scansource.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scansource/security/scansource-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ScanSource
- Distribution
- Barcodes
- Point-of-Sale
- AIDC
- Inventory
- Order Management
- E-Commerce
- Fortune 1000
---
