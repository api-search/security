---
api_specs:
- filename: pentonym-com-account-api-openapi.yml
  format: yaml
  label: Pentonym Account API
  slug: pentonym-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-account-api-openapi.yml
- filename: pentonym-com-billing-api-openapi.yml
  format: yaml
  label: Pentonym Billing API
  slug: pentonym-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-billing-api-openapi.yml
- filename: pentonym-com-classify-api-openapi.yml
  format: yaml
  label: Pentonym Classify API
  slug: pentonym-com-classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-classify-api-openapi.yml
- filename: pentonym-com-connect-api-openapi.yml
  format: yaml
  label: Pentonym Connect API
  slug: pentonym-com-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-connect-api-openapi.yml
- filename: pentonym-com-health-api-openapi.yml
  format: yaml
  label: Pentonym Health API
  slug: pentonym-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-health-api-openapi.yml
- filename: pentonym-com-matters-api-openapi.yml
  format: yaml
  label: Pentonym Matters API
  slug: pentonym-com-matters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-matters-api-openapi.yml
- filename: pentonym-com-mcp-api-openapi.yml
  format: yaml
  label: Pentonym MCP API
  slug: pentonym-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-mcp-api-openapi.yml
- filename: pentonym-com-oauth-api-openapi.yml
  format: yaml
  label: Pentonym OAuth API
  slug: pentonym-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-oauth-api-openapi.yml
- filename: pentonym-com-screen-api-openapi.yml
  format: yaml
  label: Pentonym Screen API
  slug: pentonym-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-screen-api-openapi.yml
- filename: pentonym-com-v-api-openapi.yml
  format: yaml
  label: Pentonym V API
  slug: pentonym-com-v-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-v-api-openapi.yml
- filename: pentonym-com-watch-api-openapi.yml
  format: yaml
  label: Pentonym Watch API
  slug: pentonym-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-watch-api-openapi.yml
- filename: pentonym-com-well-known-api-openapi.yml
  format: yaml
  label: Pentonym .well Known API
  slug: pentonym-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-well-known-api-openapi.yml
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
  domain: pentonym.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 11:33:15 2027 GMT
  host: pentonym.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 11:50:03 2027 GMT
  host: api.pentonym.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pentonym Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pentonym, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pentonym
provider_slug: pentonym-com
slug: pentonym-com-domain-security
source_filename: pentonym-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pentonym.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 11:33:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.pentonym.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 11:50:03 2027 GMT\n  hsts: null\ndomains:\n- domain: pentonym.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pentonym-com/security/pentonym-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Trademarks
- Branding
- Clearance
---
