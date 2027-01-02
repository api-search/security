---
api_specs:
- filename: howtoromania-io-billing-api-openapi.yml
  format: yaml
  label: HowToRomania Billing API
  slug: howtoromania-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-billing-api-openapi.yml
- filename: howtoromania-io-bnr-rates-free-api-openapi.yml
  format: yaml
  label: HowToRomania BNR rates (free) API
  slug: howtoromania-io-bnr-rates-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-bnr-rates-free-api-openapi.yml
- filename: howtoromania-io-companies-api-openapi.yml
  format: yaml
  label: HowToRomania Companies API
  slug: howtoromania-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-companies-api-openapi.yml
- filename: howtoromania-io-courts-api-openapi.yml
  format: yaml
  label: HowToRomania Courts API
  slug: howtoromania-io-courts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-courts-api-openapi.yml
- filename: howtoromania-io-e-factura-api-openapi.yml
  format: yaml
  label: HowToRomania E Factura API
  slug: howtoromania-io-e-factura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-e-factura-api-openapi.yml
- filename: howtoromania-io-keys-api-openapi.yml
  format: yaml
  label: HowToRomania Keys API
  slug: howtoromania-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-keys-api-openapi.yml
- filename: howtoromania-io-legislation-api-openapi.yml
  format: yaml
  label: HowToRomania Legislation API
  slug: howtoromania-io-legislation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-legislation-api-openapi.yml
- filename: howtoromania-io-me-api-openapi.yml
  format: yaml
  label: HowToRomania Me API
  slug: howtoromania-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-me-api-openapi.yml
- filename: howtoromania-io-pricing-api-openapi.yml
  format: yaml
  label: HowToRomania Pricing API
  slug: howtoromania-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-pricing-api-openapi.yml
- filename: howtoromania-io-validation-api-openapi.yml
  format: yaml
  label: HowToRomania Validation API
  slug: howtoromania-io-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-validation-api-openapi.yml
- filename: howtoromania-io-base-data-free-api-openapi.yml
  format: yaml
  label: HowToRomania Base data (free) API
  slug: howtoromania-io-base-data-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoromania-io/openapi/howtoromania-io-base-data-free-api-openapi.yml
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
  domain: howtoromania.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 13:09:45 2027 GMT
  host: howtoromania.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 12:33:18 2027 GMT
  host: api.howtoromania.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HowToRomania Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HowToRomania, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HowToRomania
provider_slug: howtoromania-io
slug: howtoromania-io-domain-security
source_filename: howtoromania-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: howtoromania.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:09:45 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.howtoromania.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:33:18 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: howtoromania.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/howtoromania-io/security/howtoromania-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Finance
- Legal
- Artificial Intelligence
---
