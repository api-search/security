---
api_specs:
- filename: mobly-activations-api-openapi.yml
  format: yaml
  label: Mob.ly Activations API
  slug: mobly-activations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobly/openapi/mobly-activations-api-openapi.yml
- filename: mobly-events-api-openapi.yml
  format: yaml
  label: Mob.ly Events API
  slug: mobly-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobly/openapi/mobly-events-api-openapi.yml
- filename: mobly-industryevents-api-openapi.yml
  format: yaml
  label: Mob.ly Industry Events API
  slug: mobly-industryevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobly/openapi/mobly-industryevents-api-openapi.yml
- filename: mobly-leadactivityevents-api-openapi.yml
  format: yaml
  label: Mob.ly Lead Activity Events API
  slug: mobly-leadactivityevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobly/openapi/mobly-leadactivityevents-api-openapi.yml
- filename: mobly-leads-api-openapi.yml
  format: yaml
  label: Mob.ly Leads API
  slug: mobly-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobly/openapi/mobly-leads-api-openapi.yml
- filename: mobly-tag-groups-api-openapi.yml
  format: yaml
  label: Mob.ly Tag Groups API
  slug: mobly-tag-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobly/openapi/mobly-tag-groups-api-openapi.yml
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
  domain: getmobly.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - twilio
hosts:
- cert_expires: Feb 15 22:37:12 2027 GMT
  host: www.getmobly.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 05:00:27 2027 GMT
  host: help.getmobly.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 01:34:49 2027 GMT
  host: core-api.getmobly.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mob.ly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mob.ly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mob.ly
provider_slug: mobly
slug: mobly-domain-security
source_filename: mobly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getmobly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 22:37:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.getmobly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 05:00:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: core-api.getmobly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 01:34:49 2027 GMT\n  hsts: false\ndomains:\n- domain: getmobly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mobly/security/mobly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Event
- Event Marketing
- Lead Capture
- Lead Enrichment
- B2B
- Marketing
- Go-To-Market
- Artificial Intelligence
- CRM
- Marketing Automation
- Trade Shows
- Data Enrichment
---
