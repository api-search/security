---
api_specs:
- filename: cspriceapi-com-buyorder-prices-api-openapi.yml
  format: yaml
  label: cspriceapi-com Buyorder Prices API
  slug: cspriceapi-com-buyorder-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cspriceapi-com/openapi/cspriceapi-com-buyorder-prices-api-openapi.yml
- filename: cspriceapi-com-float-ranged-api-openapi.yml
  format: yaml
  label: cspriceapi-com Float Ranged API
  slug: cspriceapi-com-float-ranged-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cspriceapi-com/openapi/cspriceapi-com-float-ranged-api-openapi.yml
- filename: cspriceapi-com-indexes-api-openapi.yml
  format: yaml
  label: cspriceapi-com Indexes API
  slug: cspriceapi-com-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cspriceapi-com/openapi/cspriceapi-com-indexes-api-openapi.yml
- filename: cspriceapi-com-listing-prices-api-openapi.yml
  format: yaml
  label: cspriceapi-com Listing Prices API
  slug: cspriceapi-com-listing-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cspriceapi-com/openapi/cspriceapi-com-listing-prices-api-openapi.yml
- filename: cspriceapi-com-price-history-api-openapi.yml
  format: yaml
  label: cspriceapi-com Price History API
  slug: cspriceapi-com-price-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cspriceapi-com/openapi/cspriceapi-com-price-history-api-openapi.yml
- filename: cspriceapi-com-sales-data-api-openapi.yml
  format: yaml
  label: cspriceapi-com Sales Data API
  slug: cspriceapi-com-sales-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cspriceapi-com/openapi/cspriceapi-com-sales-data-api-openapi.yml
- filename: cspriceapi-com-steam-api-openapi.yml
  format: yaml
  label: cspriceapi-com Steam API
  slug: cspriceapi-com-steam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cspriceapi-com/openapi/cspriceapi-com-steam-api-openapi.yml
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
  domain: cspriceapi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 07:20:51 2027 GMT
  host: cspriceapi.com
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
- cert_expires: Jan 27 07:27:17 2027 GMT
  host: api.cspriceapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: cspriceapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for cspriceapi-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: cspriceapi-com
provider_slug: cspriceapi-com
slug: cspriceapi-com-domain-security
source_filename: cspriceapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cspriceapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 07:20:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cspriceapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:27:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cspriceapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cspriceapi-com/security/cspriceapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Gaming
- Price Data
- Marketplace
---
