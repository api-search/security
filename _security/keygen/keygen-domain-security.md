---
api_specs:
- filename: keygen-artifacts-api-openapi.yml
  format: yaml
  label: Keygen Artifacts API
  slug: keygen-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygen/openapi/keygen-artifacts-api-openapi.yml
- filename: keygen-components-api-openapi.yml
  format: yaml
  label: Keygen Components API
  slug: keygen-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygen/openapi/keygen-components-api-openapi.yml
- filename: keygen-entitlements-api-openapi.yml
  format: yaml
  label: Keygen Entitlements API
  slug: keygen-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygen/openapi/keygen-entitlements-api-openapi.yml
- filename: keygen-licenses-api-openapi.yml
  format: yaml
  label: Keygen Licenses API
  slug: keygen-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygen/openapi/keygen-licenses-api-openapi.yml
- filename: keygen-machines-api-openapi.yml
  format: yaml
  label: Keygen Machines API
  slug: keygen-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygen/openapi/keygen-machines-api-openapi.yml
- filename: keygen-policies-api-openapi.yml
  format: yaml
  label: Keygen Policies API
  slug: keygen-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygen/openapi/keygen-policies-api-openapi.yml
- filename: keygen-processes-api-openapi.yml
  format: yaml
  label: Keygen Processes API
  slug: keygen-processes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygen/openapi/keygen-processes-api-openapi.yml
- filename: keygen-products-api-openapi.yml
  format: yaml
  label: Keygen Products API
  slug: keygen-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygen/openapi/keygen-products-api-openapi.yml
- filename: keygen-releases-api-openapi.yml
  format: yaml
  label: Keygen Releases API
  slug: keygen-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygen/openapi/keygen-releases-api-openapi.yml
- filename: keygen-tokens-api-openapi.yml
  format: yaml
  label: Keygen Tokens API
  slug: keygen-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygen/openapi/keygen-tokens-api-openapi.yml
- filename: keygen-users-api-openapi.yml
  format: yaml
  label: Keygen Users API
  slug: keygen-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygen/openapi/keygen-users-api-openapi.yml
- filename: keygen-webhooks-api-openapi.yml
  format: yaml
  label: Keygen Webhooks API
  slug: keygen-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygen/openapi/keygen-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: keygen.sh
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 13:15:21 2027 GMT
  host: keygen.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Keygen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Keygen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Keygen
provider_slug: keygen
slug: keygen-domain-security
source_filename: keygen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: keygen.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 13:15:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: keygen.sh\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keygen/security/keygen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Software Licensing
- Entitlements
- License Keys
- Machine Activation
- Distribution
- Auto-Update
---
