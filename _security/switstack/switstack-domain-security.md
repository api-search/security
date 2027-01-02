---
api_specs:
- filename: switstack-auth-api-openapi.yml
  format: yaml
  label: Switstack Auth API
  slug: switstack-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switstack/openapi/switstack-auth-api-openapi.yml
- filename: switstack-bom-api-openapi.yml
  format: yaml
  label: Switstack BOM API
  slug: switstack-bom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switstack/openapi/switstack-bom-api-openapi.yml
- filename: switstack-config-api-openapi.yml
  format: yaml
  label: Switstack Config API
  slug: switstack-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switstack/openapi/switstack-config-api-openapi.yml
- filename: switstack-parser-api-openapi.yml
  format: yaml
  label: Switstack Parser API
  slug: switstack-parser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switstack/openapi/switstack-parser-api-openapi.yml
- filename: switstack-payment-api-openapi.yml
  format: yaml
  label: Switstack Payment API
  slug: switstack-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switstack/openapi/switstack-payment-api-openapi.yml
- filename: switstack-suite-api-openapi.yml
  format: yaml
  label: Switstack Suite API
  slug: switstack-suite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switstack/openapi/switstack-suite-api-openapi.yml
- filename: switstack-test-api-openapi.yml
  format: yaml
  label: Switstack Test API
  slug: switstack-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switstack/openapi/switstack-test-api-openapi.yml
- filename: switstack-validation-api-openapi.yml
  format: yaml
  label: Switstack Validation API
  slug: switstack-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switstack/openapi/switstack-validation-api-openapi.yml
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
  domain: switstack.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 02:52:03 2027 GMT
  host: www.switstack.io
  hsts: false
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
- cert_expires: Feb  4 16:27:19 2027 GMT
  host: docs.switstack.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: switcloud.switstack.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Switstack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Switstack, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Switstack
provider_slug: switstack
slug: switstack-domain-security
source_filename: switstack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.switstack.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 02:52:03 2027 GMT\n  hsts: false\n- host: docs.switstack.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 16:27:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: switcloud.switstack.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: switstack.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/switstack/security/switstack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech Insurtech
- Payments
- EMV
- Emv Level 2
- Card Present
- Point-of-Sale
- SoftPOS
- Tap to Pay
- Payment Terminals
- In-Store Payments
- PCI MPoC
- Certification Testing
- Retail Payments
- Estate Management
---
