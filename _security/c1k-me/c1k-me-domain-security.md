---
api_specs:
- filename: c1k-me-account-api-openapi.yml
  format: yaml
  label: c1k.me Account API
  slug: c1k-me-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-account-api-openapi.yml
- filename: c1k-me-analytics-api-openapi.yml
  format: yaml
  label: c1k.me Analytics API
  slug: c1k-me-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-analytics-api-openapi.yml
- filename: c1k-me-events-api-openapi.yml
  format: yaml
  label: c1k.me Events API
  slug: c1k-me-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-events-api-openapi.yml
- filename: c1k-me-import-and-export-api-openapi.yml
  format: yaml
  label: c1k.me Import and export API
  slug: c1k-me-import-and-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-import-and-export-api-openapi.yml
- filename: c1k-me-integrations-api-openapi.yml
  format: yaml
  label: c1k.me Integrations API
  slug: c1k-me-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-integrations-api-openapi.yml
- filename: c1k-me-links-api-openapi.yml
  format: yaml
  label: c1k.me Links API
  slug: c1k-me-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-links-api-openapi.yml
- filename: c1k-me-members-api-openapi.yml
  format: yaml
  label: c1k.me Members API
  slug: c1k-me-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/c1k-me/openapi/c1k-me-members-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: c1k.me
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - stripe
hosts:
- cert_expires: Mar 10 15:31:13 2027 GMT
  host: c1k.me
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
name: c1k.me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for c1k.me, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: c1k.me
provider_slug: c1k-me
slug: c1k-me-domain-security
source_filename: c1k-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: c1k.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 15:31:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: c1k.me\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/c1k-me/security/c1k-me-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Short Links
- Developer Tools
- Pricing
- OpenAPI
- MCP
---
