---
api_specs:
- filename: shippypro-addresses-api-openapi.yml
  format: yaml
  label: Shippypro Addresses API
  slug: shippypro-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-addresses-api-openapi.yml
- filename: shippypro-carriers-api-openapi.yml
  format: yaml
  label: Shippypro Carriers API
  slug: shippypro-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-carriers-api-openapi.yml
- filename: shippypro-dropoff-points-api-openapi.yml
  format: yaml
  label: Shippypro Dropoff Points API
  slug: shippypro-dropoff-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-dropoff-points-api-openapi.yml
- filename: shippypro-manifest-api-openapi.yml
  format: yaml
  label: Shippypro Manifest API
  slug: shippypro-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-manifest-api-openapi.yml
- filename: shippypro-marketplaces-api-openapi.yml
  format: yaml
  label: Shippypro Marketplaces API
  slug: shippypro-marketplaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-marketplaces-api-openapi.yml
- filename: shippypro-monitoring-api-openapi.yml
  format: yaml
  label: Shippypro Monitoring API
  slug: shippypro-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-monitoring-api-openapi.yml
- filename: shippypro-orders-api-openapi.yml
  format: yaml
  label: Shippypro Orders API
  slug: shippypro-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-orders-api-openapi.yml
- filename: shippypro-paperless-api-openapi.yml
  format: yaml
  label: Shippypro Paperless API
  slug: shippypro-paperless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-paperless-api-openapi.yml
- filename: shippypro-pickup-api-openapi.yml
  format: yaml
  label: Shippypro Pickup API
  slug: shippypro-pickup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-pickup-api-openapi.yml
- filename: shippypro-printing-api-openapi.yml
  format: yaml
  label: Shippypro Printing API
  slug: shippypro-printing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-printing-api-openapi.yml
- filename: shippypro-shipments-api-openapi.yml
  format: yaml
  label: Shippypro Shipments API
  slug: shippypro-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-shipments-api-openapi.yml
- filename: shippypro-webhooks-api-openapi.yml
  format: yaml
  label: Shippypro Webhooks API
  slug: shippypro-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-webhooks-api-openapi.yml
- filename: shippypro-white-labels-api-openapi.yml
  format: yaml
  label: Shippypro White Labels API
  slug: shippypro-white-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippypro/openapi/shippypro-white-labels-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shippypro.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 28 12:59:08 2027 GMT
  host: www.shippypro.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shippypro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shippypro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Shippypro
provider_slug: shippypro
slug: shippypro-domain-security
source_filename: shippypro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shippypro.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 12:59:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shippypro.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-21'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/shippypro/security/shippypro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Shipping
- E-Commerce
- Logistics
- Integration
- Company
---
