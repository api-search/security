---
api_specs:
- filename: scalablepress-billing-api-openapi.yml
  format: yaml
  label: Scalable Press Billing API
  slug: scalablepress-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalablepress/openapi/scalablepress-billing-api-openapi.yml
- filename: scalablepress-customization-api-openapi.yml
  format: yaml
  label: Scalable Press Customization API
  slug: scalablepress-customization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalablepress/openapi/scalablepress-customization-api-openapi.yml
- filename: scalablepress-design-api-openapi.yml
  format: yaml
  label: Scalable Press Design API
  slug: scalablepress-design-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalablepress/openapi/scalablepress-design-api-openapi.yml
- filename: scalablepress-event-api-openapi.yml
  format: yaml
  label: Scalable Press Event API
  slug: scalablepress-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalablepress/openapi/scalablepress-event-api-openapi.yml
- filename: scalablepress-mockup-api-openapi.yml
  format: yaml
  label: Scalable Press Mockup API
  slug: scalablepress-mockup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalablepress/openapi/scalablepress-mockup-api-openapi.yml
- filename: scalablepress-order-api-openapi.yml
  format: yaml
  label: Scalable Press Order API
  slug: scalablepress-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalablepress/openapi/scalablepress-order-api-openapi.yml
- filename: scalablepress-product-api-openapi.yml
  format: yaml
  label: Scalable Press Product API
  slug: scalablepress-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalablepress/openapi/scalablepress-product-api-openapi.yml
- filename: scalablepress-quote-api-openapi.yml
  format: yaml
  label: Scalable Press Quote API
  slug: scalablepress-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalablepress/openapi/scalablepress-quote-api-openapi.yml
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
  domain: scalablepress.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: scalablepress.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: api.scalablepress.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Scalable Press Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scalable Press, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Scalable Press
provider_slug: scalablepress
slug: scalablepress-domain-security
source_filename: scalablepress-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scalablepress.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: false\n- host: api.scalablepress.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: scalablepress.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scalablepress/security/scalablepress-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Print on Demand
- Fulfillment
- Apparel
- Custom Printing
- E-Commerce
- Wholesale
---
