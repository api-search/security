---
api_specs:
- filename: banyan-systems-authentication-api-openapi.yml
  format: yaml
  label: Banyan Systems Authentication API
  slug: banyan-systems-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyan-systems/openapi/banyan-systems-authentication-api-openapi.yml
- filename: banyan-systems-card-linked-offer-api-openapi.yml
  format: yaml
  label: Banyan Systems Card Linked Offer API
  slug: banyan-systems-card-linked-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyan-systems/openapi/banyan-systems-card-linked-offer-api-openapi.yml
- filename: banyan-systems-consent-api-openapi.yml
  format: yaml
  label: Banyan Systems Consent API
  slug: banyan-systems-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyan-systems/openapi/banyan-systems-consent-api-openapi.yml
- filename: banyan-systems-enriched-data-api-openapi.yml
  format: yaml
  label: Banyan Systems Enriched Data API
  slug: banyan-systems-enriched-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyan-systems/openapi/banyan-systems-enriched-data-api-openapi.yml
- filename: banyan-systems-enriched-data-merchant-service-provider-api-openapi.yml
  format: yaml
  label: Banyan Systems Enriched Data - Merchant Service Provider API
  slug: banyan-systems-enriched-data-merchant-service-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyan-systems/openapi/banyan-systems-enriched-data-merchant-service-provider-api-openapi.yml
- filename: banyan-systems-history-api-openapi.yml
  format: yaml
  label: Banyan Systems History API
  slug: banyan-systems-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyan-systems/openapi/banyan-systems-history-api-openapi.yml
- filename: banyan-systems-receipt-api-openapi.yml
  format: yaml
  label: Banyan Systems Receipt API
  slug: banyan-systems-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyan-systems/openapi/banyan-systems-receipt-api-openapi.yml
- filename: banyan-systems-tag-counter-api-openapi.yml
  format: yaml
  label: Banyan Systems Tag Counter API
  slug: banyan-systems-tag-counter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyan-systems/openapi/banyan-systems-tag-counter-api-openapi.yml
- filename: banyan-systems-transaction-api-openapi.yml
  format: yaml
  label: Banyan Systems Transaction API
  slug: banyan-systems-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyan-systems/openapi/banyan-systems-transaction-api-openapi.yml
- filename: banyan-systems-webhook-api-openapi.yml
  format: yaml
  label: Banyan Systems Webhook API
  slug: banyan-systems-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/banyan-systems/openapi/banyan-systems-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: banyan.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 17 08:11:37 2027 GMT
  host: www.banyan.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 17:20:00 2027 GMT
  host: developers.banyan.com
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
- cert_expires: Feb 13 05:03:59 2027 GMT
  host: api.banyan.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Banyan Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Banyan Systems, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Banyan Systems
provider_slug: banyan-systems
slug: banyan-systems-domain-security
source_filename: banyan-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.banyan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:11:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.banyan.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 17:20:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.banyan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 05:03:59 2027 GMT\n  hsts: false\ndomains:\n- domain: banyan.com\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/banyan-systems/security/banyan-systems-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Receipt Data
- Transaction Enrichment
- Item-Level Data
- Card-Linked Offers
- Fintech
- Payments
- Data Collaboration
- Webhook
- Data Enrichment
---
