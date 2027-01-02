---
api_specs:
- filename: alkax-io-alkax-api-api-openapi.yml
  format: yaml
  label: Alkax Alkax.Api API
  slug: alkax-io-alkax-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-alkax-api-api-openapi.yml
- filename: alkax-io-delivery-developer-api-api-openapi.yml
  format: yaml
  label: Alkax Delivery Developer API
  slug: alkax-io-delivery-developer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-delivery-developer-api-api-openapi.yml
- filename: alkax-io-delivery-intelligence-merchant-api-api-openapi.yml
  format: yaml
  label: Alkax Delivery Intelligence - Merchant API
  slug: alkax-io-delivery-intelligence-merchant-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-delivery-intelligence-merchant-api-api-openapi.yml
- filename: alkax-io-delivery-returns-api-api-openapi.yml
  format: yaml
  label: Alkax Delivery Returns API
  slug: alkax-io-delivery-returns-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-delivery-returns-api-api-openapi.yml
- filename: alkax-io-developer-sandbox-api-openapi.yml
  format: yaml
  label: Alkax Developer Sandbox API
  slug: alkax-io-developer-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-developer-sandbox-api-openapi.yml
- filename: alkax-io-digital-address-network-api-openapi.yml
  format: yaml
  label: Alkax Digital Address Network API
  slug: alkax-io-digital-address-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-digital-address-network-api-openapi.yml
- filename: alkax-io-returnproofassetendpoints-api-openapi.yml
  format: yaml
  label: Alkax Return Proof Asset Endpoints API
  slug: alkax-io-returnproofassetendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alkax-io/openapi/alkax-io-returnproofassetendpoints-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alkax.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 19:30:53 2027 GMT
  host: alkax.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Alkax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alkax, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Alkax
provider_slug: alkax-io
slug: alkax-io-domain-security
source_filename: alkax-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alkax.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 19:30:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: alkax.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alkax-io/security/alkax-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Addressing
- Geocoding
- Plus Codes
- Delivery
- Logistics
- Returns
- Africa
- MCP
---
