---
api_specs:
- filename: comunicate-eu-public-catalogue-api-openapi.yml
  format: yaml
  label: Comunicate.eu Public catalogue API
  slug: comunicate-eu-public-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-public-catalogue-api-openapi.yml
- filename: comunicate-eu-publications-api-openapi.yml
  format: yaml
  label: Comunicate.eu Publications API
  slug: comunicate-eu-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-publications-api-openapi.yml
- filename: comunicate-eu-writing-orders-api-openapi.yml
  format: yaml
  label: Comunicate.eu Writing orders API
  slug: comunicate-eu-writing-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-writing-orders-api-openapi.yml
- filename: comunicate-eu-articles-api-openapi.yml
  format: yaml
  label: Comunicate.eu Articles API
  slug: comunicate-eu-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-articles-api-openapi.yml
- filename: comunicate-eu-balance-and-reports-api-openapi.yml
  format: yaml
  label: Comunicate.eu Balance and reports API
  slug: comunicate-eu-balance-and-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-balance-and-reports-api-openapi.yml
- filename: comunicate-eu-campaigns-api-openapi.yml
  format: yaml
  label: Comunicate.eu Campaigns API
  slug: comunicate-eu-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-campaigns-api-openapi.yml
- filename: comunicate-eu-catalogue-api-openapi.yml
  format: yaml
  label: Comunicate.eu Catalogue API
  slug: comunicate-eu-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-catalogue-api-openapi.yml
- filename: comunicate-eu-checks-api-openapi.yml
  format: yaml
  label: Comunicate.eu Checks API
  slug: comunicate-eu-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-checks-api-openapi.yml
- filename: comunicate-eu-domain-audit-api-openapi.yml
  format: yaml
  label: Comunicate.eu Domain audit API
  slug: comunicate-eu-domain-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-domain-audit-api-openapi.yml
- filename: comunicate-eu-key-and-permissions-api-openapi.yml
  format: yaml
  label: Comunicate.eu Key and permissions API
  slug: comunicate-eu-key-and-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-key-and-permissions-api-openapi.yml
- filename: comunicate-eu-media-api-openapi.yml
  format: yaml
  label: Comunicate.eu Media API
  slug: comunicate-eu-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunicate-eu/openapi/comunicate-eu-media-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: comunicate.eu
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 08:46:27 2027 GMT
  host: comunicate.eu
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  6 08:46:27 2027 GMT
  host: app.comunicate.eu
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Comunicate.eu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Comunicate.eu, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Comunicate.eu
provider_slug: comunicate-eu
slug: comunicate-eu-domain-security
source_filename: comunicate-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: comunicate.eu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 08:46:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.comunicate.eu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 08:46:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: comunicate.eu\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/comunicate-eu/security/comunicate-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Press Releases
- Advertorials
- Content Marketing
- SEO
- Publishing
- Media Marketplace
- Romania
- MCP
- PR
- Media
- Link Building
- Open Data
- Webhook
- Authentication
---
