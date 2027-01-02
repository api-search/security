---
api_specs:
- filename: pdf2md-dev-config-api-openapi.yml
  format: yaml
  label: PDF2MD Config API
  slug: pdf2md-dev-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-config-api-openapi.yml
- filename: pdf2md-dev-identity-api-openapi.yml
  format: yaml
  label: PDF2MD Identity API
  slug: pdf2md-dev-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-identity-api-openapi.yml
- filename: pdf2md-dev-jobs-api-openapi.yml
  format: yaml
  label: PDF2MD Jobs API
  slug: pdf2md-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-jobs-api-openapi.yml
- filename: pdf2md-dev-settings-api-openapi.yml
  format: yaml
  label: PDF2MD Settings API
  slug: pdf2md-dev-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-settings-api-openapi.yml
- filename: pdf2md-dev-v2-account-api-openapi.yml
  format: yaml
  label: PDF2MD v2 Account API
  slug: pdf2md-dev-v2-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-account-api-openapi.yml
- filename: pdf2md-dev-v2-admin-api-openapi.yml
  format: yaml
  label: PDF2MD v2 Admin API
  slug: pdf2md-dev-v2-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-admin-api-openapi.yml
- filename: pdf2md-dev-v2-api-keys-api-openapi.yml
  format: yaml
  label: PDF2MD v2 API Keys API
  slug: pdf2md-dev-v2-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-api-keys-api-openapi.yml
- filename: pdf2md-dev-v2-auth-api-openapi.yml
  format: yaml
  label: PDF2MD v2 Auth API
  slug: pdf2md-dev-v2-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-auth-api-openapi.yml
- filename: pdf2md-dev-v2-billing-api-openapi.yml
  format: yaml
  label: PDF2MD v2 Billing API
  slug: pdf2md-dev-v2-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-billing-api-openapi.yml
- filename: pdf2md-dev-v2-jobs-api-openapi.yml
  format: yaml
  label: PDF2MD v2 Jobs API
  slug: pdf2md-dev-v2-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-jobs-api-openapi.yml
- filename: pdf2md-dev-v2-mcp-api-openapi.yml
  format: yaml
  label: PDF2MD v2 MCP API
  slug: pdf2md-dev-v2-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-mcp-api-openapi.yml
- filename: pdf2md-dev-v2-webhooks-api-openapi.yml
  format: yaml
  label: PDF2MD v2 Webhooks API
  slug: pdf2md-dev-v2-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-webhooks-api-openapi.yml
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
  domain: pdf2md.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: huskyhaul.online
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 06:45:15 2027 GMT
  host: pdf2md.dev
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
- cert_expires: Feb  8 14:47:39 2027 GMT
  host: pdf2md.huskyhaul.online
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PDF2MD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDF2MD, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PDF2MD
provider_slug: pdf2md-dev
slug: pdf2md-dev-domain-security
source_filename: pdf2md-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdf2md.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:45:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: pdf2md.huskyhaul.online\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 14:47:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pdf2md.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: huskyhaul.online\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdf2md-dev/security/pdf2md-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PDF
- Conversion
- Markdown
- OCR
---
