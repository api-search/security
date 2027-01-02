---
api_specs:
- filename: apiskins-com-buy-orders-api-openapi.yml
  format: yaml
  label: API Skins Buy orders API
  slug: apiskins-com-buy-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-buy-orders-api-openapi.yml
- filename: apiskins-com-items-api-openapi.yml
  format: yaml
  label: API Skins Items API
  slug: apiskins-com-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-items-api-openapi.yml
- filename: apiskins-com-offers-api-openapi.yml
  format: yaml
  label: API Skins Offers API
  slug: apiskins-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-offers-api-openapi.yml
- filename: apiskins-com-robot-for-dmarket-api-openapi.yml
  format: yaml
  label: API Skins Robot for DMarket API
  slug: apiskins-com-robot-for-dmarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-robot-for-dmarket-api-openapi.yml
- filename: apiskins-com-robot-for-market-csgo-com-api-openapi.yml
  format: yaml
  label: API Skins Robot for market.csgo.com API
  slug: apiskins-com-robot-for-market-csgo-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-robot-for-market-csgo-com-api-openapi.yml
- filename: apiskins-com-sales-history-api-openapi.yml
  format: yaml
  label: API Skins Sales history API
  slug: apiskins-com-sales-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-sales-history-api-openapi.yml
- filename: apiskins-com-steam-inventory-api-openapi.yml
  format: yaml
  label: API Skins Steam inventory API
  slug: apiskins-com-steam-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-steam-inventory-api-openapi.yml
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
  domain: apiskins.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 00:19:59 2027 GMT
  host: apiskins.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 00:16:53 2027 GMT
  host: api.apiskins.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: API Skins Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API Skins, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: API Skins
provider_slug: apiskins-com
slug: apiskins-com-domain-security
source_filename: apiskins-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apiskins.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 00:19:59 2027 GMT\n  hsts: false\n- host: api.apiskins.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 00:16:53 2027 GMT\n  hsts: null\ndomains:\n- domain: apiskins.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apiskins-com/security/apiskins-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- CS2
- Skin Trading
- Price Comparison
---
