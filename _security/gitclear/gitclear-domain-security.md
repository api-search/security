---
api_specs:
- filename: gitclear-api-tokens-api-openapi.yml
  format: yaml
  label: GitClear API Tokens API
  slug: gitclear-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitclear/openapi/gitclear-api-tokens-api-openapi.yml
- filename: gitclear-code-introspection-api-openapi.yml
  format: yaml
  label: GitClear Code Introspection API
  slug: gitclear-code-introspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitclear/openapi/gitclear-code-introspection-api-openapi.yml
- filename: gitclear-data-audit-api-openapi.yml
  format: yaml
  label: GitClear Data Audit API
  slug: gitclear-data-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitclear/openapi/gitclear-data-audit-api-openapi.yml
- filename: gitclear-developers-api-openapi.yml
  format: yaml
  label: GitClear Developers API
  slug: gitclear-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitclear/openapi/gitclear-developers-api-openapi.yml
- filename: gitclear-imports-api-openapi.yml
  format: yaml
  label: GitClear Imports API
  slug: gitclear-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitclear/openapi/gitclear-imports-api-openapi.yml
- filename: gitclear-releases-api-openapi.yml
  format: yaml
  label: GitClear Releases API
  slug: gitclear-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitclear/openapi/gitclear-releases-api-openapi.yml
- filename: gitclear-reports-api-openapi.yml
  format: yaml
  label: GitClear Reports API
  slug: gitclear-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitclear/openapi/gitclear-reports-api-openapi.yml
- filename: gitclear-teams-api-openapi.yml
  format: yaml
  label: GitClear Teams API
  slug: gitclear-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitclear/openapi/gitclear-teams-api-openapi.yml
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
  domain: gitclear.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 00:12:55 2027 GMT
  host: www.gitclear.com
  hsts: true
  hsts_max_age: 63072000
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
name: GitClear Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GitClear, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GitClear
provider_slug: gitclear
slug: gitclear-domain-security
source_filename: gitclear-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gitclear.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 00:12:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gitclear.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gitclear/security/gitclear-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Code Analytics
- Commit Analytics
- Developer Productivity
- Diff Delta
- Engineering Metrics
---
