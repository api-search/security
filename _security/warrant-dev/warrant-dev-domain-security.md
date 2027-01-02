---
api_specs:
- filename: warrant-dev-check-api-openapi.yml
  format: yaml
  label: Warrant Check API
  slug: warrant-dev-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warrant-dev/openapi/warrant-dev-check-api-openapi.yml
- filename: warrant-dev-object-types-api-openapi.yml
  format: yaml
  label: Warrant Object Types API
  slug: warrant-dev-object-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warrant-dev/openapi/warrant-dev-object-types-api-openapi.yml
- filename: warrant-dev-objects-api-openapi.yml
  format: yaml
  label: Warrant Objects API
  slug: warrant-dev-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warrant-dev/openapi/warrant-dev-objects-api-openapi.yml
- filename: warrant-dev-warrants-api-openapi.yml
  format: yaml
  label: Warrant Warrants API
  slug: warrant-dev-warrants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warrant-dev/openapi/warrant-dev-warrants-api-openapi.yml
- filename: warrant-dev-roles-permissions-api-openapi.yml
  format: yaml
  label: Warrant Roles & Permissions API
  slug: warrant-dev-roles-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warrant-dev/openapi/warrant-dev-roles-permissions-api-openapi.yml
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
  domain: warrant.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 26 07:09:19 2027 GMT
  host: warrant.dev
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.warrant.dev
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Warrant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Warrant, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Warrant
provider_slug: warrant-dev
slug: warrant-dev-domain-security
source_filename: warrant-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: warrant.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 07:09:19 2027 GMT\n  hsts: false\n- host: api.warrant.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: warrant.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/warrant-dev/security/warrant-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Access Control
- Authorization
- Fine-Grained Authorization
- FGA
- RBAC
- ReBAC
- ABAC
- Zanzibar
- Permissions
- Open Source
- Retired
---
