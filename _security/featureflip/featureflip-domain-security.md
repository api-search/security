---
api_specs:
- filename: featureflip-client-sdk-api-openapi.yml
  format: yaml
  label: Featureflip Client SDK API
  slug: featureflip-client-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featureflip/openapi/featureflip-client-sdk-api-openapi.yml
- filename: featureflip-environments-api-openapi.yml
  format: yaml
  label: Featureflip Environments API
  slug: featureflip-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featureflip/openapi/featureflip-environments-api-openapi.yml
- filename: featureflip-feature-flags-api-openapi.yml
  format: yaml
  label: Featureflip Feature Flags API
  slug: featureflip-feature-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featureflip/openapi/featureflip-feature-flags-api-openapi.yml
- filename: featureflip-me-api-openapi.yml
  format: yaml
  label: Featureflip Me API
  slug: featureflip-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featureflip/openapi/featureflip-me-api-openapi.yml
- filename: featureflip-organizations-api-openapi.yml
  format: yaml
  label: Featureflip Organizations API
  slug: featureflip-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featureflip/openapi/featureflip-organizations-api-openapi.yml
- filename: featureflip-projects-api-openapi.yml
  format: yaml
  label: Featureflip Projects API
  slug: featureflip-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featureflip/openapi/featureflip-projects-api-openapi.yml
- filename: featureflip-sdk-keys-api-openapi.yml
  format: yaml
  label: Featureflip SDK Keys API
  slug: featureflip-sdk-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featureflip/openapi/featureflip-sdk-keys-api-openapi.yml
- filename: featureflip-server-sdk-api-openapi.yml
  format: yaml
  label: Featureflip Server SDK API
  slug: featureflip-server-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featureflip/openapi/featureflip-server-sdk-api-openapi.yml
- filename: featureflip-user-segments-api-openapi.yml
  format: yaml
  label: Featureflip User Segments API
  slug: featureflip-user-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featureflip/openapi/featureflip-user-segments-api-openapi.yml
- filename: featureflip-webhooks-api-openapi.yml
  format: yaml
  label: Featureflip Webhooks API
  slug: featureflip-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featureflip/openapi/featureflip-webhooks-api-openapi.yml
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
  domain: featureflip.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 13:55:36 2027 GMT
  host: featureflip.io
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
- cert_expires: Mar  4 18:07:52 2027 GMT
  host: eval.featureflip.io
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
- cert_expires: Mar  4 18:07:52 2027 GMT
  host: api.featureflip.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Featureflip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Featureflip, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Featureflip
provider_slug: featureflip
slug: featureflip-domain-security
source_filename: featureflip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: featureflip.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 13:55:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: eval.featureflip.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:07:52 2027 GMT\n  hsts: null\n- host: api.featureflip.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:07:52 2027 GMT\n  hsts: null\ndomains:\n- domain: featureflip.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/featureflip/security/featureflip-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Feature Flags
- Feature Management
- feature flag cleanup
- Progressive Delivery
- Experimentation
- feature flags as code
- OpenFeature
- MCP
- Developer Tools
- DevOps/CI-CD
---
