---
api_specs:
- filename: antwork-io-accounts-api-openapi.yml
  format: yaml
  label: Antwork Accounts API
  slug: antwork-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-accounts-api-openapi.yml
- filename: antwork-io-analytics-api-openapi.yml
  format: yaml
  label: Antwork Analytics API
  slug: antwork-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-analytics-api-openapi.yml
- filename: antwork-io-campaigns-api-openapi.yml
  format: yaml
  label: Antwork Campaigns API
  slug: antwork-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-campaigns-api-openapi.yml
- filename: antwork-io-media-api-openapi.yml
  format: yaml
  label: Antwork Media API
  slug: antwork-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-media-api-openapi.yml
- filename: antwork-io-platforms-api-openapi.yml
  format: yaml
  label: Antwork Platforms API
  slug: antwork-io-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-platforms-api-openapi.yml
- filename: antwork-io-posts-api-openapi.yml
  format: yaml
  label: Antwork Posts API
  slug: antwork-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-posts-api-openapi.yml
- filename: antwork-io-usage-api-openapi.yml
  format: yaml
  label: Antwork Usage API
  slug: antwork-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-usage-api-openapi.yml
- filename: antwork-io-workspaces-api-openapi.yml
  format: yaml
  label: Antwork Workspaces API
  slug: antwork-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: antwork.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 05:12:27 2027 GMT
  host: antwork.io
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
name: Antwork Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Antwork, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Antwork
provider_slug: antwork-io
slug: antwork-io-domain-security
source_filename: antwork-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: antwork.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:12:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: antwork.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/antwork-io/security/antwork-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Social Media
- Automation
- Scheduler
- Marketing
---
