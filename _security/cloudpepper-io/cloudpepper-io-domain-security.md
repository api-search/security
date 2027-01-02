---
api_specs:
- filename: cloudpepper-io-backup-providers-api-openapi.yml
  format: yaml
  label: Cloudpepper Backup Providers API
  slug: cloudpepper-io-backup-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudpepper-io/openapi/cloudpepper-io-backup-providers-api-openapi.yml
- filename: cloudpepper-io-backup-schedules-api-openapi.yml
  format: yaml
  label: Cloudpepper Backup Schedules API
  slug: cloudpepper-io-backup-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudpepper-io/openapi/cloudpepper-io-backup-schedules-api-openapi.yml
- filename: cloudpepper-io-backups-api-openapi.yml
  format: yaml
  label: Cloudpepper Backups API
  slug: cloudpepper-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudpepper-io/openapi/cloudpepper-io-backups-api-openapi.yml
- filename: cloudpepper-io-billing-api-openapi.yml
  format: yaml
  label: Cloudpepper Billing API
  slug: cloudpepper-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudpepper-io/openapi/cloudpepper-io-billing-api-openapi.yml
- filename: cloudpepper-io-instance-logs-api-openapi.yml
  format: yaml
  label: Cloudpepper Instance Logs API
  slug: cloudpepper-io-instance-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudpepper-io/openapi/cloudpepper-io-instance-logs-api-openapi.yml
- filename: cloudpepper-io-instance-modules-api-openapi.yml
  format: yaml
  label: Cloudpepper Instance Modules API
  slug: cloudpepper-io-instance-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudpepper-io/openapi/cloudpepper-io-instance-modules-api-openapi.yml
- filename: cloudpepper-io-instance-templates-api-openapi.yml
  format: yaml
  label: Cloudpepper Instance Templates API
  slug: cloudpepper-io-instance-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudpepper-io/openapi/cloudpepper-io-instance-templates-api-openapi.yml
- filename: cloudpepper-io-odoo-instances-api-openapi.yml
  format: yaml
  label: Cloudpepper Odoo Instances API
  slug: cloudpepper-io-odoo-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudpepper-io/openapi/cloudpepper-io-odoo-instances-api-openapi.yml
- filename: cloudpepper-io-query-insights-api-openapi.yml
  format: yaml
  label: Cloudpepper Query Insights API
  slug: cloudpepper-io-query-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudpepper-io/openapi/cloudpepper-io-query-insights-api-openapi.yml
- filename: cloudpepper-io-server-info-api-openapi.yml
  format: yaml
  label: Cloudpepper Server Info API
  slug: cloudpepper-io-server-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudpepper-io/openapi/cloudpepper-io-server-info-api-openapi.yml
- filename: cloudpepper-io-users-api-openapi.yml
  format: yaml
  label: Cloudpepper Users API
  slug: cloudpepper-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudpepper-io/openapi/cloudpepper-io-users-api-openapi.yml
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
  domain: cloudpepper.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - google
hosts:
- cert_expires: Feb  2 17:19:51 2027 GMT
  host: cloudpepper.io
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
- cert_expires: Feb 19 19:14:34 2027 GMT
  host: api.cloudpepper.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cloudpepper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloudpepper, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cloudpepper
provider_slug: cloudpepper-io
slug: cloudpepper-io-domain-security
source_filename: cloudpepper-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cloudpepper.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 17:19:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.cloudpepper.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 19:14:34 2027 GMT\n  hsts: false\ndomains:\n- domain: cloudpepper.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudpepper-io/security/cloudpepper-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Odoo
- Hosting
- Cloud Control Panel
- ERP
- Managed Hosting
- DevOps
- Backups
- MCP
---
