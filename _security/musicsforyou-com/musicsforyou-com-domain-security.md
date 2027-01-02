---
api_specs:
- filename: musicsforyou-com-account-api-openapi.yml
  format: yaml
  label: 桃源 Account API
  slug: musicsforyou-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-account-api-openapi.yml
- filename: musicsforyou-com-billing-api-openapi.yml
  format: yaml
  label: 桃源 Billing API
  slug: musicsforyou-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-billing-api-openapi.yml
- filename: musicsforyou-com-catalog-api-openapi.yml
  format: yaml
  label: 桃源 Catalog API
  slug: musicsforyou-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-catalog-api-openapi.yml
- filename: musicsforyou-com-compose-api-openapi.yml
  format: yaml
  label: 桃源 Compose API
  slug: musicsforyou-com-compose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-compose-api-openapi.yml
- filename: musicsforyou-com-edit-api-openapi.yml
  format: yaml
  label: 桃源 Edit API
  slug: musicsforyou-com-edit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-edit-api-openapi.yml
- filename: musicsforyou-com-generate-api-openapi.yml
  format: yaml
  label: 桃源 Generate API
  slug: musicsforyou-com-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-generate-api-openapi.yml
- filename: musicsforyou-com-keys-api-openapi.yml
  format: yaml
  label: 桃源 Keys API
  slug: musicsforyou-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-keys-api-openapi.yml
- filename: musicsforyou-com-library-api-openapi.yml
  format: yaml
  label: 桃源 Library API
  slug: musicsforyou-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/musicsforyou-com/openapi/musicsforyou-com-library-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: musicsforyou.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 17:39:57 2027 GMT
  host: www.musicsforyou.com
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
- cert_expires: Feb  5 05:29:40 2027 GMT
  host: api.musicsforyou.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 桃源 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 桃源, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: 桃源
provider_slug: musicsforyou-com
slug: musicsforyou-com-domain-security
source_filename: musicsforyou-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.musicsforyou.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:39:57 2027 GMT\n  hsts: false\n- host: api.musicsforyou.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 05:29:40 2027 GMT\n  hsts: false\ndomains:\n- domain: musicsforyou.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/musicsforyou-com/security/musicsforyou-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
