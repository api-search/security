---
api_specs:
- filename: hobbycardindex-com-bulk-files-api-openapi.yml
  format: yaml
  label: Hobby Card Index bulk files API
  slug: hobbycardindex-com-bulk-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-bulk-files-api-openapi.yml
- filename: hobbycardindex-com-catalog-api-openapi.yml
  format: yaml
  label: Hobby Card Index Catalog API
  slug: hobbycardindex-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-catalog-api-openapi.yml
- filename: hobbycardindex-com-collection-api-openapi.yml
  format: yaml
  label: Hobby Card Index Collection API
  slug: hobbycardindex-com-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-collection-api-openapi.yml
- filename: hobbycardindex-com-market-api-openapi.yml
  format: yaml
  label: Hobby Card Index Market API
  slug: hobbycardindex-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-market-api-openapi.yml
- filename: hobbycardindex-com-mcp-api-openapi.yml
  format: yaml
  label: Hobby Card Index MCP API
  slug: hobbycardindex-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-mcp-api-openapi.yml
- filename: hobbycardindex-com-prices-api-openapi.yml
  format: yaml
  label: Hobby Card Index Prices API
  slug: hobbycardindex-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-prices-api-openapi.yml
- filename: hobbycardindex-com-sales-api-openapi.yml
  format: yaml
  label: Hobby Card Index Sales API
  slug: hobbycardindex-com-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-sales-api-openapi.yml
- filename: hobbycardindex-com-scan-api-openapi.yml
  format: yaml
  label: Hobby Card Index Scan API
  slug: hobbycardindex-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-scan-api-openapi.yml
- filename: hobbycardindex-com-slabs-and-certs-api-openapi.yml
  format: yaml
  label: Hobby Card Index slabs and certs API
  slug: hobbycardindex-com-slabs-and-certs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-slabs-and-certs-api-openapi.yml
- filename: hobbycardindex-com-usage-api-openapi.yml
  format: yaml
  label: Hobby Card Index Usage API
  slug: hobbycardindex-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-usage-api-openapi.yml
- filename: hobbycardindex-com-watch-list-and-webhooks-api-openapi.yml
  format: yaml
  label: Hobby Card Index watch list and webhooks API
  slug: hobbycardindex-com-watch-list-and-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-watch-list-and-webhooks-api-openapi.yml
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
  domain: hobbycardindex.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 05:01:28 2027 GMT
  host: hobbycardindex.com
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
name: Hobby Card Index Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hobby Card Index, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hobby Card Index
provider_slug: hobbycardindex-com
slug: hobbycardindex-com-domain-security
source_filename: hobbycardindex-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hobbycardindex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:01:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hobbycardindex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hobbycardindex-com/security/hobbycardindex-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cards
- Pricing
- Sports
- Collectibles
- Trading
---
