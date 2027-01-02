---
api_specs:
- filename: files-fm-app-api-openapi.yml
  format: yaml
  label: Files.fm App API
  slug: files-fm-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-app-api-openapi.yml
- filename: files-fm-auth-session-api-openapi.yml
  format: yaml
  label: Files.fm Auth & Session API
  slug: files-fm-auth-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-auth-session-api-openapi.yml
- filename: files-fm-calendar-api-openapi.yml
  format: yaml
  label: Files.fm Calendar API
  slug: files-fm-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-calendar-api-openapi.yml
- filename: files-fm-dms-api-openapi.yml
  format: yaml
  label: Files.fm DMS API
  slug: files-fm-dms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-dms-api-openapi.yml
- filename: files-fm-e-signature-api-openapi.yml
  format: yaml
  label: Files.fm E Signature API
  slug: files-fm-e-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-e-signature-api-openapi.yml
- filename: files-fm-encryption-e2e-api-openapi.yml
  format: yaml
  label: Files.fm Encryption (E2E) API
  slug: files-fm-encryption-e2e-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-encryption-e2e-api-openapi.yml
- filename: files-fm-files-api-openapi.yml
  format: yaml
  label: Files.fm Files API
  slug: files-fm-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-files-api-openapi.yml
- filename: files-fm-folders-api-openapi.yml
  format: yaml
  label: Files.fm Folders API
  slug: files-fm-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-folders-api-openapi.yml
- filename: files-fm-mcp-api-openapi.yml
  format: yaml
  label: Files.fm MCP API
  slug: files-fm-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-mcp-api-openapi.yml
- filename: files-fm-recycle-bin-api-openapi.yml
  format: yaml
  label: Files.fm Recycle Bin API
  slug: files-fm-recycle-bin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-recycle-bin-api-openapi.yml
- filename: files-fm-search-api-openapi.yml
  format: yaml
  label: Files.fm Search API
  slug: files-fm-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-search-api-openapi.yml
- filename: files-fm-sharing-previews-api-openapi.yml
  format: yaml
  label: Files.fm Sharing & Previews API
  slug: files-fm-sharing-previews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-sharing-previews-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: files.fm
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 12 13:49:53 2027 GMT
  host: files.fm
  hsts: true
  hsts_max_age: 15552000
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
name: Files.fm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Files.fm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Files.fm
provider_slug: files-fm
slug: files-fm-domain-security
source_filename: files-fm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: files.fm\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 13:49:53 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: files.fm\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/files-fm/security/files-fm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cloud Storage
- File Sharing
- Document Management
- WebDAV
- MCP
- Latvia
- Company
---
