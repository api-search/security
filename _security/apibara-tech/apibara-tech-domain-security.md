---
api_specs:
- filename: apibara-tech-filters-api-openapi.yml
  format: yaml
  label: Apibara.tech Filters API
  slug: apibara-tech-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibara-tech/openapi/apibara-tech-filters-api-openapi.yml
- filename: apibara-tech-image-proxy-api-openapi.yml
  format: yaml
  label: Apibara.tech Image Proxy API
  slug: apibara-tech-image-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibara-tech/openapi/apibara-tech-image-proxy-api-openapi.yml
- filename: apibara-tech-locations-api-openapi.yml
  format: yaml
  label: Apibara.tech Locations API
  slug: apibara-tech-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibara-tech/openapi/apibara-tech-locations-api-openapi.yml
- filename: apibara-tech-related-vehicles-api-openapi.yml
  format: yaml
  label: Apibara.tech Related Vehicles API
  slug: apibara-tech-related-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibara-tech/openapi/apibara-tech-related-vehicles-api-openapi.yml
- filename: apibara-tech-shipping-api-openapi.yml
  format: yaml
  label: Apibara.tech Shipping API
  slug: apibara-tech-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibara-tech/openapi/apibara-tech-shipping-api-openapi.yml
- filename: apibara-tech-url-tools-api-openapi.yml
  format: yaml
  label: Apibara.tech URL Tools API
  slug: apibara-tech-url-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibara-tech/openapi/apibara-tech-url-tools-api-openapi.yml
- filename: apibara-tech-usage-api-openapi.yml
  format: yaml
  label: Apibara.tech Usage API
  slug: apibara-tech-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibara-tech/openapi/apibara-tech-usage-api-openapi.yml
- filename: apibara-tech-vehicle-history-api-openapi.yml
  format: yaml
  label: Apibara.tech Vehicle History API
  slug: apibara-tech-vehicle-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibara-tech/openapi/apibara-tech-vehicle-history-api-openapi.yml
- filename: apibara-tech-vehicles-api-openapi.yml
  format: yaml
  label: Apibara.tech Vehicles API
  slug: apibara-tech-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibara-tech/openapi/apibara-tech-vehicles-api-openapi.yml
- filename: apibara-tech-change-stream-api-openapi.yml
  format: yaml
  label: Apibara.tech Change Stream API
  slug: apibara-tech-change-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibara-tech/openapi/apibara-tech-change-stream-api-openapi.yml
- filename: apibara-tech-market-api-openapi.yml
  format: yaml
  label: Apibara.tech Market API
  slug: apibara-tech-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibara-tech/openapi/apibara-tech-market-api-openapi.yml
- filename: apibara-tech-vehicle-auction-api-openapi.yml
  format: yaml
  label: Apibara.tech Vehicle Auction API
  slug: apibara-tech-vehicle-auction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apibara-tech/openapi/apibara-tech-vehicle-auction-api-openapi.yml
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
  domain: apibara.tech
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 17:30:12 2027 GMT
  host: apibara.tech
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apibara.tech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apibara.tech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apibara.tech
provider_slug: apibara-tech
slug: apibara-tech-domain-security
source_filename: apibara-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apibara.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 17:30:12 2027 GMT\n  hsts: false\ndomains:\n- domain: apibara.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apibara-tech/security/apibara-tech-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automotive
- Vehicle Auction Data
- Copart
- IAAI
- Vin History
- Marketplace
- REST API
- Vehicle Auctions
- Salvage Auctions
- VIN Data
- Used-Car Marketplace Data
- Data Infrastructure
- Data as a Service
- REST
- JSON:API
- MCP
- Agent-Native
---
