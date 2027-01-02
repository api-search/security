---
api_specs:
- filename: slashforms-ai-check-ins-api-openapi.yml
  format: yaml
  label: SlashForms Check Ins API
  slug: slashforms-ai-check-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-check-ins-api-openapi.yml
- filename: slashforms-ai-documents-api-openapi.yml
  format: yaml
  label: SlashForms Documents API
  slug: slashforms-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-documents-api-openapi.yml
- filename: slashforms-ai-events-api-openapi.yml
  format: yaml
  label: SlashForms Events API
  slug: slashforms-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-events-api-openapi.yml
- filename: slashforms-ai-exports-api-openapi.yml
  format: yaml
  label: SlashForms Exports API
  slug: slashforms-ai-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-exports-api-openapi.yml
- filename: slashforms-ai-form-specs-api-openapi.yml
  format: yaml
  label: SlashForms Form Specs API
  slug: slashforms-ai-form-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-form-specs-api-openapi.yml
- filename: slashforms-ai-forms-api-openapi.yml
  format: yaml
  label: SlashForms Forms API
  slug: slashforms-ai-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-forms-api-openapi.yml
- filename: slashforms-ai-pages-api-openapi.yml
  format: yaml
  label: SlashForms Pages API
  slug: slashforms-ai-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-pages-api-openapi.yml
- filename: slashforms-ai-path-mounts-api-openapi.yml
  format: yaml
  label: SlashForms Path Mounts API
  slug: slashforms-ai-path-mounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-path-mounts-api-openapi.yml
- filename: slashforms-ai-submissions-api-openapi.yml
  format: yaml
  label: SlashForms Submissions API
  slug: slashforms-ai-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-submissions-api-openapi.yml
- filename: slashforms-ai-webhooks-api-openapi.yml
  format: yaml
  label: SlashForms Webhooks API
  slug: slashforms-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashforms-ai/openapi/slashforms-ai-webhooks-api-openapi.yml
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
  domain: slashforms.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - zoom
hosts:
- cert_expires: Feb 12 19:17:36 2027 GMT
  host: slashforms.ai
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
- cert_expires: Feb 11 03:29:54 2027 GMT
  host: api.slashforms.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SlashForms Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SlashForms, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SlashForms
provider_slug: slashforms-ai
slug: slashforms-ai-domain-security
source_filename: slashforms-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slashforms.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 19:17:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.slashforms.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:29:54 2027 GMT\n  hsts: null\ndomains:\n- domain: slashforms.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slashforms-ai/security/slashforms-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- No-Code
- Forms
- Lead Generation
- Booking
---
