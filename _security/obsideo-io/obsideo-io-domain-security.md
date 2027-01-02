---
api_specs:
- filename: obsideo-io-account-api-openapi.yml
  format: yaml
  label: Obsideo Account API
  slug: obsideo-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-account-api-openapi.yml
- filename: obsideo-io-auth-api-openapi.yml
  format: yaml
  label: Obsideo Auth API
  slug: obsideo-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-auth-api-openapi.yml
- filename: obsideo-io-billing-api-openapi.yml
  format: yaml
  label: Obsideo Billing API
  slug: obsideo-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-billing-api-openapi.yml
- filename: obsideo-io-health-api-openapi.yml
  format: yaml
  label: Obsideo Health API
  slug: obsideo-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-health-api-openapi.yml
- filename: obsideo-io-import-api-openapi.yml
  format: yaml
  label: Obsideo Import API
  slug: obsideo-io-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-import-api-openapi.yml
- filename: obsideo-io-notices-api-openapi.yml
  format: yaml
  label: Obsideo Notices API
  slug: obsideo-io-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-notices-api-openapi.yml
- filename: obsideo-io-shares-api-openapi.yml
  format: yaml
  label: Obsideo Shares API
  slug: obsideo-io-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-shares-api-openapi.yml
- filename: obsideo-io-trial-api-openapi.yml
  format: yaml
  label: Obsideo Trial API
  slug: obsideo-io-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsideo-io/openapi/obsideo-io-trial-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: obsideo.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 06:13:53 2027 GMT
  host: obsideo.io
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
name: Obsideo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Obsideo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Obsideo
provider_slug: obsideo-io
slug: obsideo-io-domain-security
source_filename: obsideo-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: obsideo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:13:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: obsideo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/obsideo-io/security/obsideo-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Storage
- Object Storage
- S3 Compatible
- Encryption
- Backups
- Decentralized Storage
- MCP
---
