---
api_specs:
- filename: lumdeck-com-guest-api-openapi.yml
  format: yaml
  label: Lumdeck Guest API
  slug: lumdeck-com-guest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumdeck-com/openapi/lumdeck-com-guest-api-openapi.yml
- filename: lumdeck-com-presentations-api-openapi.yml
  format: yaml
  label: Lumdeck Presentations API
  slug: lumdeck-com-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumdeck-com/openapi/lumdeck-com-presentations-api-openapi.yml
- filename: lumdeck-com-shares-api-openapi.yml
  format: yaml
  label: Lumdeck Shares API
  slug: lumdeck-com-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumdeck-com/openapi/lumdeck-com-shares-api-openapi.yml
- filename: lumdeck-com-workspace-api-openapi.yml
  format: yaml
  label: Lumdeck Workspace API
  slug: lumdeck-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumdeck-com/openapi/lumdeck-com-workspace-api-openapi.yml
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
  domain: lumdeck.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar  1 18:16:17 2027 GMT
  host: lumdeck.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lumdeck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lumdeck, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Lumdeck
provider_slug: lumdeck-com
slug: lumdeck-com-domain-security
source_filename: lumdeck-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lumdeck.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 18:16:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lumdeck.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - facebook\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lumdeck-com/security/lumdeck-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Presentation
- Sharing
- Web Service
- Video
---
