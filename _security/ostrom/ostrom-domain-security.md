---
api_specs:
- filename: ostrom-auth-api-openapi.yml
  format: yaml
  label: Ostrom Auth API
  slug: ostrom-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrom/openapi/ostrom-auth-api-openapi.yml
- filename: ostrom-contracts-api-openapi.yml
  format: yaml
  label: Ostrom Contracts API
  slug: ostrom-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrom/openapi/ostrom-contracts-api-openapi.yml
- filename: ostrom-orders-api-openapi.yml
  format: yaml
  label: Ostrom Orders API
  slug: ostrom-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrom/openapi/ostrom-orders-api-openapi.yml
- filename: ostrom-prices-api-openapi.yml
  format: yaml
  label: Ostrom Prices API
  slug: ostrom-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrom/openapi/ostrom-prices-api-openapi.yml
- filename: ostrom-products-api-openapi.yml
  format: yaml
  label: Ostrom Products API
  slug: ostrom-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrom/openapi/ostrom-products-api-openapi.yml
- filename: ostrom-users-api-openapi.yml
  format: yaml
  label: Ostrom Users API
  slug: ostrom-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrom/openapi/ostrom-users-api-openapi.yml
- filename: ostrom-webhooks-api-openapi.yml
  format: yaml
  label: Ostrom Webhooks API
  slug: ostrom-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ostrom/openapi/ostrom-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ostrom.de
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ostrom-api.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 17:58:51 2027 GMT
  host: ostrom.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 06:27:44 2027 GMT
  host: docs.ostrom-api.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: production.ostrom-api.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ostrom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ostrom, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ostrom
provider_slug: ostrom
slug: ostrom-domain-security
source_filename: ostrom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ostrom.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 17:58:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ostrom-api.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 06:27:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: production.ostrom-api.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: ostrom.de\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ostrom-api.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ostrom/security/ostrom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Energy
- Electricity
- Renewable Energy
- Smart Meter
- Dynamic Pricing
- Germany
- Sustainability
- Webhook
---
