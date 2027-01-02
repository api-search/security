---
api_specs:
- filename: warplink-app-agent-sign-up-api-openapi.yml
  format: yaml
  label: WarpLink Agent sign-up API
  slug: warplink-app-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-agent-sign-up-api-openapi.yml
- filename: warplink-app-analytics-api-openapi.yml
  format: yaml
  label: WarpLink Analytics API
  slug: warplink-app-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-analytics-api-openapi.yml
- filename: warplink-app-apps-api-openapi.yml
  format: yaml
  label: WarpLink Apps API
  slug: warplink-app-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-apps-api-openapi.yml
- filename: warplink-app-attribution-api-openapi.yml
  format: yaml
  label: WarpLink Attribution API
  slug: warplink-app-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-attribution-api-openapi.yml
- filename: warplink-app-domains-api-openapi.yml
  format: yaml
  label: WarpLink Domains API
  slug: warplink-app-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-domains-api-openapi.yml
- filename: warplink-app-exports-api-openapi.yml
  format: yaml
  label: WarpLink Exports API
  slug: warplink-app-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-exports-api-openapi.yml
- filename: warplink-app-installs-api-openapi.yml
  format: yaml
  label: WarpLink Installs API
  slug: warplink-app-installs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-installs-api-openapi.yml
- filename: warplink-app-invitations-api-openapi.yml
  format: yaml
  label: WarpLink Invitations API
  slug: warplink-app-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-invitations-api-openapi.yml
- filename: warplink-app-keys-api-openapi.yml
  format: yaml
  label: WarpLink Keys API
  slug: warplink-app-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-keys-api-openapi.yml
- filename: warplink-app-links-api-openapi.yml
  format: yaml
  label: WarpLink Links API
  slug: warplink-app-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-links-api-openapi.yml
- filename: warplink-app-organizations-api-openapi.yml
  format: yaml
  label: WarpLink Organizations API
  slug: warplink-app-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-organizations-api-openapi.yml
- filename: warplink-app-referrals-api-openapi.yml
  format: yaml
  label: WarpLink Referrals API
  slug: warplink-app-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-referrals-api-openapi.yml
- filename: warplink-app-sdk-api-openapi.yml
  format: yaml
  label: WarpLink SDK API
  slug: warplink-app-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-sdk-api-openapi.yml
- filename: warplink-app-webhooks-api-openapi.yml
  format: yaml
  label: WarpLink Webhooks API
  slug: warplink-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warplink-app/openapi/warplink-app-webhooks-api-openapi.yml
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
  domain: warplink.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 00:57:46 2027 GMT
  host: warplink.app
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
- cert_expires: Feb 20 00:57:46 2027 GMT
  host: api.warplink.app
  hsts: null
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
name: WarpLink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WarpLink, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WarpLink
provider_slug: warplink-app
slug: warplink-app-domain-security
source_filename: warplink-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: warplink.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 00:57:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.warplink.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 00:57:46 2027 GMT\n  hsts: null\ndomains:\n- domain: warplink.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/warplink-app/security/warplink-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Mobile
- Deep Linking
- Attribution
- Analytics
- SDK
---
