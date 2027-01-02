---
api_specs:
- filename: turink-com-account-api-key-controller-api-openapi.yml
  format: yaml
  label: Turink Account API Key Controller API
  slug: turink-com-account-api-key-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-account-api-key-controller-api-openapi.yml
- filename: turink-com-account-note-color-controller-api-openapi.yml
  format: yaml
  label: Turink Account Note Color Controller API
  slug: turink-com-account-note-color-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-account-note-color-controller-api-openapi.yml
- filename: turink-com-account-storage-controller-api-openapi.yml
  format: yaml
  label: Turink Account Storage Controller API
  slug: turink-com-account-storage-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-account-storage-controller-api-openapi.yml
- filename: turink-com-auth-controller-api-openapi.yml
  format: yaml
  label: Turink Auth Controller API
  slug: turink-com-auth-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-auth-controller-api-openapi.yml
- filename: turink-com-document-controller-api-openapi.yml
  format: yaml
  label: Turink Document Controller API
  slug: turink-com-document-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-document-controller-api-openapi.yml
- filename: turink-com-document-edit-controller-api-openapi.yml
  format: yaml
  label: Turink Document Edit Controller API
  slug: turink-com-document-edit-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-document-edit-controller-api-openapi.yml
- filename: turink-com-document-note-controller-api-openapi.yml
  format: yaml
  label: Turink Document Note Controller API
  slug: turink-com-document-note-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-document-note-controller-api-openapi.yml
- filename: turink-com-group-controller-api-openapi.yml
  format: yaml
  label: Turink Group Controller API
  slug: turink-com-group-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-group-controller-api-openapi.yml
- filename: turink-com-image-controller-api-openapi.yml
  format: yaml
  label: Turink Image Controller API
  slug: turink-com-image-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-image-controller-api-openapi.yml
- filename: turink-com-my-note-controller-api-openapi.yml
  format: yaml
  label: Turink My Note Controller API
  slug: turink-com-my-note-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-my-note-controller-api-openapi.yml
- filename: turink-com-public-docs-controller-api-openapi.yml
  format: yaml
  label: Turink Public Docs Controller API
  slug: turink-com-public-docs-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-public-docs-controller-api-openapi.yml
- filename: turink-com-share-meta-controller-api-openapi.yml
  format: yaml
  label: Turink Share Meta Controller API
  slug: turink-com-share-meta-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turink-com/openapi/turink-com-share-meta-controller-api-openapi.yml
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
  domain: turink.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 17:01:42 2027 GMT
  host: turink.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 17:01:39 2027 GMT
  host: postmd.turink.com
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Turink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Turink, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Turink
provider_slug: turink-com
slug: turink-com-domain-security
source_filename: turink-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: turink.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 17:01:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: postmd.turink.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:01:39 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: turink.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turink-com/security/turink-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Agentic Engineering
- AI Agents
- macOS Utilities
- Research Publications
- Markdown Sharing
- Transcription
---
