---
api_specs:
- filename: aconite-io-account-api-openapi.yml
  format: yaml
  label: Plinth Account API
  slug: aconite-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-account-api-openapi.yml
- filename: aconite-io-admin-api-openapi.yml
  format: yaml
  label: Plinth Admin API
  slug: aconite-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-admin-api-openapi.yml
- filename: aconite-io-artifacts-api-openapi.yml
  format: yaml
  label: Plinth Artifacts API
  slug: aconite-io-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-artifacts-api-openapi.yml
- filename: aconite-io-auth-api-openapi.yml
  format: yaml
  label: Plinth Auth API
  slug: aconite-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-auth-api-openapi.yml
- filename: aconite-io-comments-api-openapi.yml
  format: yaml
  label: Plinth Comments API
  slug: aconite-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-comments-api-openapi.yml
- filename: aconite-io-connections-api-openapi.yml
  format: yaml
  label: Plinth Connections API
  slug: aconite-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-connections-api-openapi.yml
- filename: aconite-io-live-editing-api-openapi.yml
  format: yaml
  label: Plinth Live editing API
  slug: aconite-io-live-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-live-editing-api-openapi.yml
- filename: aconite-io-reports-api-openapi.yml
  format: yaml
  label: Plinth Reports API
  slug: aconite-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-reports-api-openapi.yml
- filename: aconite-io-shared-data-api-openapi.yml
  format: yaml
  label: Plinth Shared data API
  slug: aconite-io-shared-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-shared-data-api-openapi.yml
- filename: aconite-io-sharing-api-openapi.yml
  format: yaml
  label: Plinth Sharing API
  slug: aconite-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-sharing-api-openapi.yml
- filename: aconite-io-viewing-api-openapi.yml
  format: yaml
  label: Plinth Viewing API
  slug: aconite-io-viewing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aconite-io/openapi/aconite-io-viewing-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aconite.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Mar 12 04:17:34 2027 GMT
  host: aconite.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Plinth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plinth, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Plinth
provider_slug: aconite-io
slug: aconite-io-domain-security
source_filename: aconite-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aconite.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 04:17:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: aconite.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aconite-io/security/aconite-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AI Agents
- MCP
- Artifact Hosting
- HTML Publishing
- Open Source
- Collaboration
- Developer Tools
---
