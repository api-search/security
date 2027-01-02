---
api_specs:
- filename: fusebit-accounts-api-openapi.yml
  format: yaml
  label: Fusebit Accounts API
  slug: fusebit-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-accounts-api-openapi.yml
- filename: fusebit-boundaries-api-openapi.yml
  format: yaml
  label: Fusebit Boundaries API
  slug: fusebit-boundaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-boundaries-api-openapi.yml
- filename: fusebit-clients-api-openapi.yml
  format: yaml
  label: Fusebit Clients API
  slug: fusebit-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-clients-api-openapi.yml
- filename: fusebit-connector-api-openapi.yml
  format: yaml
  label: Fusebit Connector API
  slug: fusebit-connector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-connector-api-openapi.yml
- filename: fusebit-connector-tags-api-openapi.yml
  format: yaml
  label: Fusebit Connector/Tags API
  slug: fusebit-connector-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-connector-tags-api-openapi.yml
- filename: fusebit-functions-api-openapi.yml
  format: yaml
  label: Fusebit Functions API
  slug: fusebit-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-functions-api-openapi.yml
- filename: fusebit-identity-api-openapi.yml
  format: yaml
  label: Fusebit Identity API
  slug: fusebit-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-identity-api-openapi.yml
- filename: fusebit-identity-tags-api-openapi.yml
  format: yaml
  label: Fusebit Identity/Tags API
  slug: fusebit-identity-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-identity-tags-api-openapi.yml
- filename: fusebit-install-api-openapi.yml
  format: yaml
  label: Fusebit Install API
  slug: fusebit-install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-install-api-openapi.yml
- filename: fusebit-install-tags-api-openapi.yml
  format: yaml
  label: Fusebit Install/Tags API
  slug: fusebit-install-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-install-tags-api-openapi.yml
- filename: fusebit-integration-api-openapi.yml
  format: yaml
  label: Fusebit Integration API
  slug: fusebit-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-integration-api-openapi.yml
- filename: fusebit-integration-tags-api-openapi.yml
  format: yaml
  label: Fusebit Integration/Tags API
  slug: fusebit-integration-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-integration-tags-api-openapi.yml
- filename: fusebit-issuers-api-openapi.yml
  format: yaml
  label: Fusebit Issuers API
  slug: fusebit-issuers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-issuers-api-openapi.yml
- filename: fusebit-registry-api-openapi.yml
  format: yaml
  label: Fusebit Registry API
  slug: fusebit-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-registry-api-openapi.yml
- filename: fusebit-session-api-openapi.yml
  format: yaml
  label: Fusebit Session API
  slug: fusebit-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-session-api-openapi.yml
- filename: fusebit-storage-api-openapi.yml
  format: yaml
  label: Fusebit Storage API
  slug: fusebit-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-storage-api-openapi.yml
- filename: fusebit-subscriptions-api-openapi.yml
  format: yaml
  label: Fusebit Subscriptions API
  slug: fusebit-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-subscriptions-api-openapi.yml
- filename: fusebit-users-api-openapi.yml
  format: yaml
  label: Fusebit Users API
  slug: fusebit-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fusebit/openapi/fusebit-users-api-openapi.yml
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
  domain: fusebit.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- host: fusebit.io
  https: false
  https_record:
    present: false
- host: api.us-west-1.on.fusebit.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fusebit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fusebit, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Fusebit
provider_slug: fusebit
slug: fusebit-domain-security
source_filename: fusebit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fusebit.io\n  https_record:\n    present: false\n  https: false\n- host: api.us-west-1.on.fusebit.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: fusebit.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fusebit/security/fusebit-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Developer Tools
- Embedded iPaaS
- Integration
- Serverless
- OAuth
- Acquired
- Defunct
- Authentication
---
