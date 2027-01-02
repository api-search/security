---
api_specs:
- filename: upapi-io-communication-api-openapi.yml
  format: yaml
  label: upapi-io Communication API
  slug: upapi-io-communication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upapi-io/openapi/upapi-io-communication-api-openapi.yml
- filename: upapi-io-data-api-openapi.yml
  format: yaml
  label: upapi-io Data API
  slug: upapi-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upapi-io/openapi/upapi-io-data-api-openapi.yml
- filename: upapi-io-developer-tools-api-openapi.yml
  format: yaml
  label: upapi-io Developer Tools API
  slug: upapi-io-developer-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upapi-io/openapi/upapi-io-developer-tools-api-openapi.yml
- filename: upapi-io-finance-api-openapi.yml
  format: yaml
  label: upapi-io Finance API
  slug: upapi-io-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upapi-io/openapi/upapi-io-finance-api-openapi.yml
- filename: upapi-io-maps-api-openapi.yml
  format: yaml
  label: upapi-io Maps API
  slug: upapi-io-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upapi-io/openapi/upapi-io-maps-api-openapi.yml
- filename: upapi-io-media-api-openapi.yml
  format: yaml
  label: upapi-io Media API
  slug: upapi-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upapi-io/openapi/upapi-io-media-api-openapi.yml
- filename: upapi-io-search-api-openapi.yml
  format: yaml
  label: upapi-io Search API
  slug: upapi-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upapi-io/openapi/upapi-io-search-api-openapi.yml
- filename: upapi-io-seo-tools-api-openapi.yml
  format: yaml
  label: upapi-io SEO tools API
  slug: upapi-io-seo-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upapi-io/openapi/upapi-io-seo-tools-api-openapi.yml
- filename: upapi-io-social-media-api-openapi.yml
  format: yaml
  label: upapi-io Social Media API
  slug: upapi-io-social-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upapi-io/openapi/upapi-io-social-media-api-openapi.yml
- filename: upapi-io-tools-api-openapi.yml
  format: yaml
  label: upapi-io Tools API
  slug: upapi-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upapi-io/openapi/upapi-io-tools-api-openapi.yml
- filename: upapi-io-utility-api-openapi.yml
  format: yaml
  label: upapi-io Utility API
  slug: upapi-io-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upapi-io/openapi/upapi-io-utility-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: upapi.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  7 07:04:22 2027 GMT
  host: upapi.io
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
- cert_expires: Mar  7 07:04:22 2027 GMT
  host: api.upapi.io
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
name: upapi-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for upapi-io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: upapi-io
provider_slug: upapi-io
slug: upapi-io-domain-security
source_filename: upapi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upapi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:04:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.upapi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:04:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: upapi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upapi-io/security/upapi-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Marketplace
- Developer Tools
- Data
- Automation
- Integration
---
