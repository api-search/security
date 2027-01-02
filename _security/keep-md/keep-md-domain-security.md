---
api_specs:
- filename: keep-md-account-api-openapi.yml
  format: yaml
  label: Keep Account API
  slug: keep-md-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keep-md/openapi/keep-md-account-api-openapi.yml
- filename: keep-md-clients-and-tokens-api-openapi.yml
  format: yaml
  label: Keep Clients and tokens API
  slug: keep-md-clients-and-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keep-md/openapi/keep-md-clients-and-tokens-api-openapi.yml
- filename: keep-md-exports-api-openapi.yml
  format: yaml
  label: Keep Exports API
  slug: keep-md-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keep-md/openapi/keep-md-exports-api-openapi.yml
- filename: keep-md-highlights-api-openapi.yml
  format: yaml
  label: Keep Highlights API
  slug: keep-md-highlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keep-md/openapi/keep-md-highlights-api-openapi.yml
- filename: keep-md-items-api-openapi.yml
  format: yaml
  label: Keep Items API
  slug: keep-md-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keep-md/openapi/keep-md-items-api-openapi.yml
- filename: keep-md-notes-api-openapi.yml
  format: yaml
  label: Keep Notes API
  slug: keep-md-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keep-md/openapi/keep-md-notes-api-openapi.yml
- filename: keep-md-projects-api-openapi.yml
  format: yaml
  label: Keep Projects API
  slug: keep-md-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keep-md/openapi/keep-md-projects-api-openapi.yml
- filename: keep-md-search-api-openapi.yml
  format: yaml
  label: Keep Search API
  slug: keep-md-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keep-md/openapi/keep-md-search-api-openapi.yml
- filename: keep-md-sources-api-openapi.yml
  format: yaml
  label: Keep Sources API
  slug: keep-md-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keep-md/openapi/keep-md-sources-api-openapi.yml
- filename: keep-md-tags-and-collections-api-openapi.yml
  format: yaml
  label: Keep Tags and collections API
  slug: keep-md-tags-and-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keep-md/openapi/keep-md-tags-and-collections-api-openapi.yml
- filename: keep-md-webhooks-api-openapi.yml
  format: yaml
  label: Keep Webhooks API
  slug: keep-md-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keep-md/openapi/keep-md-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: keep.md
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 17:21:36 2027 GMT
  host: keep.md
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
name: Keep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Keep, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Keep
provider_slug: keep-md
slug: keep-md-domain-security
source_filename: keep-md-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: keep.md\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 17:21:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: keep.md\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keep-md/security/keep-md-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Productivity
- Knowledge Management
- Markdown
- Automation
---
