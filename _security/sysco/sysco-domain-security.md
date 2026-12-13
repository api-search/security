---
api_specs:
- filename: sysco-accounts-api-openapi.yml
  format: yaml
  label: Sysco Accounts API
  slug: sysco-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysco/openapi/sysco-accounts-api-openapi.yml
- filename: sysco-deliveries-api-openapi.yml
  format: yaml
  label: Sysco Deliveries API
  slug: sysco-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysco/openapi/sysco-deliveries-api-openapi.yml
- filename: sysco-orders-api-openapi.yml
  format: yaml
  label: Sysco Orders API
  slug: sysco-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysco/openapi/sysco-orders-api-openapi.yml
- filename: sysco-pricing-api-openapi.yml
  format: yaml
  label: Sysco Pricing API
  slug: sysco-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysco/openapi/sysco-pricing-api-openapi.yml
- filename: sysco-products-api-openapi.yml
  format: yaml
  label: Sysco Products API
  slug: sysco-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysco/openapi/sysco-products-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: sysco.com
  spf: true
hosts:
- cert_expires: Dec 30 05:41:55 2026 GMT
  host: www.sysco.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Dec 22 05:46:46 2026 GMT
  host: apic-devportal.sysco.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- host: api.sysco.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sysco Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sysco, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sysco
provider_slug: sysco
slug: sysco-domain-security
source_filename: sysco-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sysco.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 05:41:55 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apic-devportal.sysco.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 22 05:46:46 2026 GMT\n  hsts: false\n- host: api.sysco.com\n  https: false\ndomains:\n- domain: sysco.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sysco/security/sysco-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 100
- Food Distribution
- Food Service
- Supply Chain
- Wholesale
- Food and Beverage
---
