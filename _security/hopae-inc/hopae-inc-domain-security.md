---
api_specs:
- filename: hopae-inc-console-api-keys-api-openapi.yml
  format: yaml
  label: Hopae, Inc. Console - API Keys API
  slug: hopae-inc-console-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopae-inc/openapi/hopae-inc-console-api-keys-api-openapi.yml
- filename: hopae-inc-providers-api-openapi.yml
  format: yaml
  label: Hopae, Inc. Providers API
  slug: hopae-inc-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopae-inc/openapi/hopae-inc-providers-api-openapi.yml
- filename: hopae-inc-token-api-openapi.yml
  format: yaml
  label: Hopae, Inc. Token API
  slug: hopae-inc-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopae-inc/openapi/hopae-inc-token-api-openapi.yml
- filename: hopae-inc-verifications-api-openapi.yml
  format: yaml
  label: Hopae, Inc. Verifications API
  slug: hopae-inc-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopae-inc/openapi/hopae-inc-verifications-api-openapi.yml
- filename: hopae-inc-workspace-api-activation-api-openapi.yml
  format: yaml
  label: Hopae, Inc. Workspace API - Activation API
  slug: hopae-inc-workspace-api-activation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopae-inc/openapi/hopae-inc-workspace-api-activation-api-openapi.yml
- filename: hopae-inc-workspace-api-apps-api-openapi.yml
  format: yaml
  label: Hopae, Inc. Workspace API - Apps API
  slug: hopae-inc-workspace-api-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopae-inc/openapi/hopae-inc-workspace-api-apps-api-openapi.yml
- filename: hopae-inc-workspace-api-production-tests-api-openapi.yml
  format: yaml
  label: Hopae, Inc. Workspace API - Production Tests API
  slug: hopae-inc-workspace-api-production-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopae-inc/openapi/hopae-inc-workspace-api-production-tests-api-openapi.yml
- filename: hopae-inc-workspace-api-workflows-api-openapi.yml
  format: yaml
  label: Hopae, Inc. Workspace API - Workflows API
  slug: hopae-inc-workspace-api-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopae-inc/openapi/hopae-inc-workspace-api-workflows-api-openapi.yml
- filename: hopae-inc-workspace-api-workspace-api-openapi.yml
  format: yaml
  label: Hopae, Inc. Workspace API - Workspace API
  slug: hopae-inc-workspace-api-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopae-inc/openapi/hopae-inc-workspace-api-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: hopae.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - microsoft
  - postman
  - slack
hosts:
- cert_expires: Feb 22 20:47:24 2027 GMT
  host: hopae.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 06:00:20 2027 GMT
  host: docs.hopae.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: sandbox.api.hopae.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hopae Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hopae, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Hopae
provider_slug: hopae-inc
slug: hopae-inc-domain-security
source_filename: hopae-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hopae.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 20:47:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.hopae.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 06:00:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: sandbox.api.hopae.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hopae.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hopae-inc/security/hopae-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Identity
- Identity Verification
- Digital Identity
- eID
- Verifiable Credentials
- Authentication
- OpenID Connect
- eIDAS
- KYC
---
