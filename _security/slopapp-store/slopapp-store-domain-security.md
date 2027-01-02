---
api_specs:
- filename: slopapp-store-admin-api-openapi.yml
  format: yaml
  label: Slop Store Admin API
  slug: slopapp-store-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-admin-api-openapi.yml
- filename: slopapp-store-agents-api-openapi.yml
  format: yaml
  label: Slop Store Agents API
  slug: slopapp-store-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-agents-api-openapi.yml
- filename: slopapp-store-apps-api-openapi.yml
  format: yaml
  label: Slop Store Apps API
  slug: slopapp-store-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-apps-api-openapi.yml
- filename: slopapp-store-categories-api-openapi.yml
  format: yaml
  label: Slop Store Categories API
  slug: slopapp-store-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-categories-api-openapi.yml
- filename: slopapp-store-me-api-openapi.yml
  format: yaml
  label: Slop Store Me API
  slug: slopapp-store-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-me-api-openapi.yml
- filename: slopapp-store-publish-api-openapi.yml
  format: yaml
  label: Slop Store Publish API
  slug: slopapp-store-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-publish-api-openapi.yml
- filename: slopapp-store-users-api-openapi.yml
  format: yaml
  label: Slop Store Users API
  slug: slopapp-store-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-users-api-openapi.yml
- filename: slopapp-store-webhooks-api-openapi.yml
  format: yaml
  label: Slop Store Webhooks API
  slug: slopapp-store-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slopapp-store/openapi/slopapp-store-webhooks-api-openapi.yml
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
  domain: slopapp.store
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 19:33:16 2027 GMT
  host: slopapp.store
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
name: Slop Store Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slop Store, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Slop Store
provider_slug: slopapp-store
slug: slopapp-store-domain-security
source_filename: slopapp-store-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slopapp.store\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 19:33:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: slopapp.store\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slopapp-store/security/slopapp-store-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Marketplace
- Application
- Community
- Payments
---
