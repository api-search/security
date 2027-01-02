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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sysco.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - postman
hosts:
- cert_expires: Dec 30 05:41:55 2026 GMT
  host: www.sysco.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 11 04:52:53 2027 GMT
  host: apic-devportal.sysco.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.sysco.com
  https: false
  https_record:
    present: false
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
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sysco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 05:41:55 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apic-devportal.sysco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 04:52:53 2027 GMT\n  hsts: false\n- host: api.sysco.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sysco.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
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
