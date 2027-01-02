---
api_specs:
- filename: officely-directory-api-openapi.yml
  format: yaml
  label: Officely Directory API
  slug: officely-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-directory-api-openapi.yml
- filename: officely-insights-api-openapi.yml
  format: yaml
  label: Officely Insights API
  slug: officely-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-insights-api-openapi.yml
- filename: officely-offices-api-openapi.yml
  format: yaml
  label: Officely Offices API
  slug: officely-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-offices-api-openapi.yml
- filename: officely-work-statuses-api-openapi.yml
  format: yaml
  label: Officely Work statuses API
  slug: officely-work-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-work-statuses-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getofficely.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 25 16:56:13 2027 GMT
  host: getofficely.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Officely Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Officely, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Officely
provider_slug: officely
slug: officely-domain-security
source_filename: officely-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getofficely.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 16:56:13 2027 GMT\n  hsts: false\ndomains:\n- domain: getofficely.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/officely/security/officely-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Workplace Management
- Desk Booking
- Room Booking
- Hybrid Work
- Facilities
- MCP
- Webhook
---
