---
api_specs:
- filename: penciled-agents-api-openapi.yml
  format: yaml
  label: Penciled Agents API
  slug: penciled-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-agents-api-openapi.yml
- filename: penciled-call-api-openapi.yml
  format: yaml
  label: Penciled Call API
  slug: penciled-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-call-api-openapi.yml
- filename: penciled-calls-api-openapi.yml
  format: yaml
  label: Penciled Calls API
  slug: penciled-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-calls-api-openapi.yml
- filename: penciled-outcomes-api-openapi.yml
  format: yaml
  label: Penciled Outcomes API
  slug: penciled-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-outcomes-api-openapi.yml
- filename: penciled-patients-api-openapi.yml
  format: yaml
  label: Penciled Patients API
  slug: penciled-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-patients-api-openapi.yml
- filename: penciled-variables-api-openapi.yml
  format: yaml
  label: Penciled Variables API
  slug: penciled-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-variables-api-openapi.yml
- filename: penciled-waitlist-api-openapi.yml
  format: yaml
  label: Penciled Waitlist API
  slug: penciled-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-waitlist-api-openapi.yml
- filename: penciled-waitlist-runs-api-openapi.yml
  format: yaml
  label: Penciled Waitlist Runs API
  slug: penciled-waitlist-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-waitlist-runs-api-openapi.yml
- filename: penciled-waitlistruns-api-openapi.yml
  format: yaml
  label: Penciled Waitlistruns API
  slug: penciled-waitlistruns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-waitlistruns-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: penciled.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 16:04:39 2027 GMT
  host: penciled.com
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
name: Penciled Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Penciled, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Penciled
provider_slug: penciled
slug: penciled-domain-security
source_filename: penciled-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: penciled.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 16:04:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: penciled.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/penciled/security/penciled-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Physical Therapy
- AI Scheduling
- Voice AI
- Patient Communication
- WebPT Integration
- Webhook
---
