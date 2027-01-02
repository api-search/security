---
api_specs:
- filename: classic-affiliate-api-openapi.yml
  format: yaml
  label: Classic Affiliate API
  slug: classic-affiliate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classic/openapi/classic-affiliate-api-openapi.yml
- filename: classic-auth-api-openapi.yml
  format: yaml
  label: Classic Auth API
  slug: classic-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classic/openapi/classic-auth-api-openapi.yml
- filename: classic-supported-assets-api-openapi.yml
  format: yaml
  label: Classic Supported Assets API
  slug: classic-supported-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classic/openapi/classic-supported-assets-api-openapi.yml
- filename: classic-supported-chains-api-openapi.yml
  format: yaml
  label: Classic Supported Chains API
  slug: classic-supported-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classic/openapi/classic-supported-chains-api-openapi.yml
- filename: classic-swaps-api-openapi.yml
  format: yaml
  label: Classic Swaps API
  slug: classic-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classic/openapi/classic-swaps-api-openapi.yml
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
  dnssec_validated: true
  domain: shapeshift.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 23:14:09 2027 GMT
  host: og.shapeshift.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:14:09 2027 GMT
  host: api.shapeshift.com
  hsts: false
  https: true
  https_record:
    alpn:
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
name: Classic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Classic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Classic
provider_slug: classic
slug: classic-domain-security
source_filename: classic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: og.shapeshift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:14:09 2027 GMT\n  hsts: null\n- host: api.shapeshift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:14:09 2027 GMT\n  hsts: false\ndomains:\n- domain: shapeshift.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/classic/security/classic-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- DEX Aggregator
- Swap
- Blockchain
- Wallets
- Self-Custody
---
