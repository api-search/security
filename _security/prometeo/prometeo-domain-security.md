---
api_specs:
- filename: prometeo-account-validation-api-openapi.yml
  format: yaml
  label: Prometeo Account Validation API
  slug: prometeo-account-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometeo/openapi/prometeo-account-validation-api-openapi.yml
- filename: prometeo-banking-api-openapi.yml
  format: yaml
  label: Prometeo Banking API
  slug: prometeo-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometeo/openapi/prometeo-banking-api-openapi.yml
- filename: prometeo-cross-border-api-openapi.yml
  format: yaml
  label: Prometeo Cross-Border API
  slug: prometeo-cross-border-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometeo/openapi/prometeo-cross-border-api-openapi.yml
- filename: prometeo-identity-api-openapi.yml
  format: yaml
  label: Prometeo Identity API
  slug: prometeo-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometeo/openapi/prometeo-identity-api-openapi.yml
- filename: prometeo-payment-api-openapi.yml
  format: yaml
  label: Prometeo Payment API
  slug: prometeo-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prometeo/openapi/prometeo-payment-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: prometeoapi.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: prometeoapi.net
  spf: false
hosts:
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: prometeoapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.2
- cert_expires: Jan 30 00:06:15 2027 GMT
  host: docs.prometeoapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May 27 06:46:38 2027 GMT
  host: fiscal.prometeoapi.net
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Prometeo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prometeo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Prometeo
provider_slug: prometeo
slug: prometeo-domain-security
source_filename: prometeo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prometeoapi.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.prometeoapi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 00:06:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: fiscal.prometeoapi.net\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 27 06:46:38 2027 GMT\n  hsts: null\ndomains:\n- domain: prometeoapi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: prometeoapi.net\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prometeo/security/prometeo-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Open Banking
- Payments
- Fintech
- Latin America
- Financial Data
- Account Validation
- Cross-Border
---
