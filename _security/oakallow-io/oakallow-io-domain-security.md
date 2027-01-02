---
api_specs:
- filename: oakallow-io-activity-api-openapi.yml
  format: yaml
  label: oakallow Activity API
  slug: oakallow-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-activity-api-openapi.yml
- filename: oakallow-io-approvals-api-openapi.yml
  format: yaml
  label: oakallow Approvals API
  slug: oakallow-io-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-approvals-api-openapi.yml
- filename: oakallow-io-billing-api-openapi.yml
  format: yaml
  label: oakallow Billing API
  slug: oakallow-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-billing-api-openapi.yml
- filename: oakallow-io-executions-api-openapi.yml
  format: yaml
  label: oakallow Executions API
  slug: oakallow-io-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-executions-api-openapi.yml
- filename: oakallow-io-internal-api-openapi.yml
  format: yaml
  label: oakallow Internal API
  slug: oakallow-io-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-internal-api-openapi.yml
- filename: oakallow-io-keyless-api-openapi.yml
  format: yaml
  label: oakallow Keyless API
  slug: oakallow-io-keyless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-keyless-api-openapi.yml
- filename: oakallow-io-methods-api-openapi.yml
  format: yaml
  label: oakallow Methods API
  slug: oakallow-io-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-methods-api-openapi.yml
- filename: oakallow-io-oakguard-api-openapi.yml
  format: yaml
  label: oakallow Oak Guard API
  slug: oakallow-io-oakguard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-oakguard-api-openapi.yml
- filename: oakallow-io-organizations-api-openapi.yml
  format: yaml
  label: oakallow Organizations API
  slug: oakallow-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-organizations-api-openapi.yml
- filename: oakallow-io-partners-api-openapi.yml
  format: yaml
  label: oakallow Partners API
  slug: oakallow-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-partners-api-openapi.yml
- filename: oakallow-io-permissionrules-api-openapi.yml
  format: yaml
  label: oakallow Permission Rules API
  slug: oakallow-io-permissionrules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-permissionrules-api-openapi.yml
- filename: oakallow-io-permissions-api-openapi.yml
  format: yaml
  label: oakallow Permissions API
  slug: oakallow-io-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-permissions-api-openapi.yml
- filename: oakallow-io-resources-api-openapi.yml
  format: yaml
  label: oakallow Resources API
  slug: oakallow-io-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-resources-api-openapi.yml
- filename: oakallow-io-status-api-openapi.yml
  format: yaml
  label: oakallow Status API
  slug: oakallow-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-status-api-openapi.yml
- filename: oakallow-io-tenants-api-openapi.yml
  format: yaml
  label: oakallow Tenants API
  slug: oakallow-io-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-tenants-api-openapi.yml
- filename: oakallow-io-tokens-api-openapi.yml
  format: yaml
  label: oakallow Tokens API
  slug: oakallow-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-tokens-api-openapi.yml
- filename: oakallow-io-tools-api-openapi.yml
  format: yaml
  label: oakallow Tools API
  slug: oakallow-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@oakallow.io"
  - 0 issue "comodoca.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oakallow.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 16:36:09 2027 GMT
  host: oakallow.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: oakallow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for oakallow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: oakallow
provider_slug: oakallow-io
slug: oakallow-io-domain-security
source_filename: oakallow-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oakallow.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 16:36:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: oakallow.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@oakallow.io\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oakallow-io/security/oakallow-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AI Agents
- Agent Security
- MCP
- Approvals
- Human-in-the-loop
- Authorization
- Audit
---
