---
api_specs:
- filename: fomr-io-domains-api-openapi.yml
  format: yaml
  label: Fomr Domains API
  slug: fomr-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-domains-api-openapi.yml
- filename: fomr-io-forms-api-openapi.yml
  format: yaml
  label: Fomr Forms API
  slug: fomr-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-forms-api-openapi.yml
- filename: fomr-io-identity-api-openapi.yml
  format: yaml
  label: Fomr Identity API
  slug: fomr-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-identity-api-openapi.yml
- filename: fomr-io-submissions-api-openapi.yml
  format: yaml
  label: Fomr Submissions API
  slug: fomr-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-submissions-api-openapi.yml
- filename: fomr-io-templates-api-openapi.yml
  format: yaml
  label: Fomr Templates API
  slug: fomr-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-templates-api-openapi.yml
- filename: fomr-io-themes-api-openapi.yml
  format: yaml
  label: Fomr Themes API
  slug: fomr-io-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-themes-api-openapi.yml
- filename: fomr-io-usage-api-openapi.yml
  format: yaml
  label: Fomr Usage API
  slug: fomr-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-usage-api-openapi.yml
- filename: fomr-io-workflows-api-openapi.yml
  format: yaml
  label: Fomr Workflows API
  slug: fomr-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-workflows-api-openapi.yml
- filename: fomr-io-workspaces-api-openapi.yml
  format: yaml
  label: Fomr Workspaces API
  slug: fomr-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fomr-io/openapi/fomr-io-workspaces-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: fomr.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar  3 17:42:43 2027 GMT
  host: fomr.io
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
name: Fomr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fomr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Fomr
provider_slug: fomr-io
slug: fomr-io-domain-security
source_filename: fomr-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fomr.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:42:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fomr.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fomr-io/security/fomr-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Forms
- Form Builder
- MCP
- AI Agents
- Surveys
- No-Code
---
