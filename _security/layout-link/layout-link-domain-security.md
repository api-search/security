---
api_specs:
- filename: layout-link-openapi-generated.yml
  format: yaml
  label: Layout API
  slug: layout-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layout-link/openapi/_ae-authored/layout-link-openapi-generated.yml
- filename: layout-link-carts-api-openapi.yml
  format: yaml
  label: Layout Carts API
  slug: layout-link-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layout-link/openapi/layout-link-carts-api-openapi.yml
- filename: layout-link-events-api-openapi.yml
  format: yaml
  label: Layout Events API
  slug: layout-link-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layout-link/openapi/layout-link-events-api-openapi.yml
- filename: layout-link-images-api-openapi.yml
  format: yaml
  label: Layout Images API
  slug: layout-link-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layout-link/openapi/layout-link-images-api-openapi.yml
- filename: layout-link-menus-api-openapi.yml
  format: yaml
  label: Layout Menus API
  slug: layout-link-menus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layout-link/openapi/layout-link-menus-api-openapi.yml
- filename: layout-link-orders-api-openapi.yml
  format: yaml
  label: Layout Orders API
  slug: layout-link-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layout-link/openapi/layout-link-orders-api-openapi.yml
- filename: layout-link-places-api-openapi.yml
  format: yaml
  label: Layout Places API
  slug: layout-link-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layout-link/openapi/layout-link-places-api-openapi.yml
- filename: layout-link-sandbox-api-openapi.yml
  format: yaml
  label: Layout Sandbox API
  slug: layout-link-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layout-link/openapi/layout-link-sandbox-api-openapi.yml
- filename: layout-link-usage-api-openapi.yml
  format: yaml
  label: Layout Usage API
  slug: layout-link-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layout-link/openapi/layout-link-usage-api-openapi.yml
- filename: layout-link-users-api-openapi.yml
  format: yaml
  label: Layout Users API
  slug: layout-link-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layout-link/openapi/layout-link-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: layout.link
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 04:25:14 2027 GMT
  host: layout.link
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 11:51:00 2027 GMT
  host: docs.layout.link
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 11:19:12 2027 GMT
  host: api.layout.link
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Layout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Layout, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Layout
provider_slug: layout-link
slug: layout-link-domain-security
source_filename: layout-link-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: layout.link\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 04:25:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.layout.link\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 11:51:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.layout.link\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:19:12 2027 GMT\n  hsts: false\ndomains:\n- domain: layout.link\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/layout-link/security/layout-link-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Food
- Ordering
- Restaurant
- Developers
---
