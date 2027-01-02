---
api_specs:
- filename: terac-feasibility-api-openapi.yml
  format: yaml
  label: Terac Feasibility API
  slug: terac-feasibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-feasibility-api-openapi.yml
- filename: terac-filters-api-openapi.yml
  format: yaml
  label: Terac Filters API
  slug: terac-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-filters-api-openapi.yml
- filename: terac-hours-api-openapi.yml
  format: yaml
  label: Terac Hours API
  slug: terac-hours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-hours-api-openapi.yml
- filename: terac-opportunities-api-openapi.yml
  format: yaml
  label: Terac Opportunities API
  slug: terac-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-opportunities-api-openapi.yml
- filename: terac-organizations-api-openapi.yml
  format: yaml
  label: Terac Organizations API
  slug: terac-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-organizations-api-openapi.yml
- filename: terac-projects-api-openapi.yml
  format: yaml
  label: Terac Projects API
  slug: terac-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-projects-api-openapi.yml
- filename: terac-submissions-api-openapi.yml
  format: yaml
  label: Terac Submissions API
  slug: terac-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-submissions-api-openapi.yml
- filename: terac-webhooks-api-openapi.yml
  format: yaml
  label: Terac Webhooks API
  slug: terac-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terac/openapi/terac-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: terac.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 13 05:31:03 2027 GMT
  host: terac.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Terac Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Terac, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Terac
provider_slug: terac
slug: terac-domain-security
source_filename: terac-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: terac.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 05:31:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: terac.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/terac/security/terac-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Market Research
- User Research
- Human Data
- AI Training
- Expert Network
- Participant Recruitment
- MCP
- Webhook
---
