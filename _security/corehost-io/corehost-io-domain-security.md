---
api_specs:
- filename: corehost-io-account-api-openapi.yml
  format: yaml
  label: CoreHost Account API
  slug: corehost-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-account-api-openapi.yml
- filename: corehost-io-apps-api-openapi.yml
  format: yaml
  label: CoreHost Apps API
  slug: corehost-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-apps-api-openapi.yml
- filename: corehost-io-backups-api-openapi.yml
  format: yaml
  label: CoreHost Backups API
  slug: corehost-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-backups-api-openapi.yml
- filename: corehost-io-billing-api-openapi.yml
  format: yaml
  label: CoreHost Billing API
  slug: corehost-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-billing-api-openapi.yml
- filename: corehost-io-public-api-openapi.yml
  format: yaml
  label: CoreHost Public API
  slug: corehost-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-public-api-openapi.yml
- filename: corehost-io-requests-api-openapi.yml
  format: yaml
  label: CoreHost Requests API
  slug: corehost-io-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-requests-api-openapi.yml
- filename: corehost-io-settings-api-openapi.yml
  format: yaml
  label: CoreHost Settings API
  slug: corehost-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-settings-api-openapi.yml
- filename: corehost-io-token-management-api-openapi.yml
  format: yaml
  label: CoreHost Token management API
  slug: corehost-io-token-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-token-management-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: corehost.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 29 13:14:36 2027 GMT
  host: corehost.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CoreHost Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CoreHost, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CoreHost
provider_slug: corehost-io
slug: corehost-io-domain-security
source_filename: corehost-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: corehost.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 13:14:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: corehost.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/corehost-io/security/corehost-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hosting
- Managed Hosting
- Open Source
- Self-Hosting
- Cloud
- MCP
- Backups
---
