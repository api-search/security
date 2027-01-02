---
api_specs:
- filename: swoop-checkout-sessions-api-openapi.yml
  format: yaml
  label: Swoop Checkout sessions API
  slug: swoop-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-checkout-sessions-api-openapi.yml
- filename: swoop-customers-api-openapi.yml
  format: yaml
  label: Swoop Customers API
  slug: swoop-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-customers-api-openapi.yml
- filename: swoop-payments-api-openapi.yml
  format: yaml
  label: Swoop Payments API
  slug: swoop-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-payments-api-openapi.yml
- filename: swoop-webhooks-api-openapi.yml
  format: yaml
  label: Swoop Webhooks API
  slug: swoop-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-webhooks-api-openapi.yml
- filename: swoop-refunds-api-openapi.yml
  format: yaml
  label: Swoop Refunds API
  slug: swoop-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swoop/openapi/swoop-refunds-api-openapi.yml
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
  domain: swoop.com.ng
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 09:00:26 2027 GMT
  host: www.swoop.com.ng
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
- cert_expires: Feb 15 07:33:38 2027 GMT
  host: swoop.com.ng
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
- host: api.swoop.com.ng
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''api.swoop.c'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Swoop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swoop, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Swoop
provider_slug: swoop
slug: swoop-domain-security
source_filename: swoop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.swoop.com.ng\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:00:26 2027 GMT\n  hsts: false\n- host: swoop.com.ng\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:33:38 2027 GMT\n  hsts: false\n- host: api.swoop.com.ng\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''api.swoop.c'\n  hsts: null\ndomains:\n- domain: swoop.com.ng\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swoop/security/swoop-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Food Delivery
- E-Commerce
- Payments
- Africa
- Nigeria
- Super App
- Mobile App
- Consumer
---
