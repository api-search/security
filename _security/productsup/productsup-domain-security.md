---
api_specs:
- filename: productsup-batches-api-openapi.yml
  format: yaml
  label: Productsup Batches API
  slug: productsup-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-batches-api-openapi.yml
- filename: productsup-consumer-offsets-api-openapi.yml
  format: yaml
  label: Productsup Consumer Offsets API
  slug: productsup-consumer-offsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-consumer-offsets-api-openapi.yml
- filename: productsup-items-api-openapi.yml
  format: yaml
  label: Productsup Items API
  slug: productsup-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-items-api-openapi.yml
- filename: productsup-products-api-openapi.yml
  format: yaml
  label: Productsup Products API
  slug: productsup-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-products-api-openapi.yml
- filename: productsup-root-endpoint-api-openapi.yml
  format: yaml
  label: Productsup Root endpoint API
  slug: productsup-root-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-root-endpoint-api-openapi.yml
- filename: productsup-streams-api-openapi.yml
  format: yaml
  label: Productsup Streams API
  slug: productsup-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-streams-api-openapi.yml
- filename: productsup-webhooks-api-openapi.yml
  format: yaml
  label: Productsup Webhooks API
  slug: productsup-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productsup/openapi/productsup-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: productsup.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 12 08:09:05 2027 GMT
  host: www.productsup.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Productsup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Productsup, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Productsup
provider_slug: productsup
slug: productsup-domain-security
source_filename: productsup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.productsup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 08:09:05 2027 GMT\n  hsts: null\ndomains:\n- domain: productsup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/productsup/security/productsup-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Feed Management
- Content Syndication
- Commerce Platform
- Product Data
- Advertising
- Marketplace
- AI Channels
- Supplier Onboarding
---
