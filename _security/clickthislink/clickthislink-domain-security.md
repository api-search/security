---
api_specs:
- filename: clickthislink-badge-api-openapi.yml
  format: yaml
  label: ClickThisLink Badge API
  slug: clickthislink-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickthislink/openapi/clickthislink-badge-api-openapi.yml
- filename: clickthislink-badge-svg-api-openapi.yml
  format: yaml
  label: ClickThisLink Badge.svg API
  slug: clickthislink-badge-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickthislink/openapi/clickthislink-badge-svg-api-openapi.yml
- filename: clickthislink-check-api-openapi.yml
  format: yaml
  label: ClickThisLink Check API
  slug: clickthislink-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickthislink/openapi/clickthislink-check-api-openapi.yml
- filename: clickthislink-share-png-api-openapi.yml
  format: yaml
  label: ClickThisLink Share.png API
  slug: clickthislink-share-png-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickthislink/openapi/clickthislink-share-png-api-openapi.yml
- filename: clickthislink-share-svg-api-openapi.yml
  format: yaml
  label: ClickThisLink Share.svg API
  slug: clickthislink-share-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickthislink/openapi/clickthislink-share-svg-api-openapi.yml
- filename: clickthislink-opt-out-api-openapi.yml
  format: yaml
  label: ClickThisLink opt Out API
  slug: clickthislink-opt-out-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickthislink/openapi/clickthislink-opt-out-api-openapi.yml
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
  domain: clickthislink.xyz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 03:54:05 2027 GMT
  host: clickthislink.xyz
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
name: ClickThisLink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClickThisLink, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ClickThisLink
provider_slug: clickthislink
slug: clickthislink-domain-security
source_filename: clickthislink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clickthislink.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 03:54:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: clickthislink.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clickthislink/security/clickthislink-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- SEO
- Artificial Intelligence
- Visibility
- Generative Engine Optimization
- Answer Engine Optimization
---
