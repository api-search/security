---
api_specs:
- filename: makefx-app-asset-api-openapi.yml
  format: yaml
  label: makefx Asset API
  slug: makefx-app-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makefx-app/openapi/makefx-app-asset-api-openapi.yml
- filename: makefx-app-auth-api-openapi.yml
  format: yaml
  label: makefx Auth API
  slug: makefx-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makefx-app/openapi/makefx-app-auth-api-openapi.yml
- filename: makefx-app-link-api-openapi.yml
  format: yaml
  label: makefx Link API
  slug: makefx-app-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makefx-app/openapi/makefx-app-link-api-openapi.yml
- filename: makefx-app-models-api-openapi.yml
  format: yaml
  label: makefx Models API
  slug: makefx-app-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makefx-app/openapi/makefx-app-models-api-openapi.yml
- filename: makefx-app-oauth-api-openapi.yml
  format: yaml
  label: makefx OAuth API
  slug: makefx-app-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makefx-app/openapi/makefx-app-oauth-api-openapi.yml
- filename: makefx-app-p-api-openapi.yml
  format: yaml
  label: makefx P API
  slug: makefx-app-p-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makefx-app/openapi/makefx-app-p-api-openapi.yml
- filename: makefx-app-service-api-openapi.yml
  format: yaml
  label: makefx Service API
  slug: makefx-app-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makefx-app/openapi/makefx-app-service-api-openapi.yml
- filename: makefx-app-space-api-openapi.yml
  format: yaml
  label: makefx Space API
  slug: makefx-app-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makefx-app/openapi/makefx-app-space-api-openapi.yml
- filename: makefx-app-user-api-openapi.yml
  format: yaml
  label: makefx User API
  slug: makefx-app-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makefx-app/openapi/makefx-app-user-api-openapi.yml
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
  domain: makefx.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 12 14:46:17 2027 GMT
  host: makefx.app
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
name: makefx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for makefx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: makefx
provider_slug: makefx-app
slug: makefx-app-domain-security
source_filename: makefx-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: makefx.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:46:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: makefx.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/makefx-app/security/makefx-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Media
- Platform
- Creators
- Payments
---
