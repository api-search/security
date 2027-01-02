---
api_specs:
- filename: audito-lat-audit-api-openapi.yml
  format: yaml
  label: audito-lat Audit API
  slug: audito-lat-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audito-lat/openapi/audito-lat-audit-api-openapi.yml
- filename: audito-lat-deep-api-openapi.yml
  format: yaml
  label: audito-lat Deep API
  slug: audito-lat-deep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audito-lat/openapi/audito-lat-deep-api-openapi.yml
- filename: audito-lat-report-api-openapi.yml
  format: yaml
  label: audito-lat Report API
  slug: audito-lat-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audito-lat/openapi/audito-lat-report-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: audito.lat
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: audito.lat
  https: false
  https_record:
    present: false
- host: agent.audito.lat
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: audito-lat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for audito-lat, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: audito-lat
provider_slug: audito-lat
slug: audito-lat-domain-security
source_filename: audito-lat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: audito.lat\n  https_record:\n    present: false\n  https: false\n- host: agent.audito.lat\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: audito.lat\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/audito-lat/security/audito-lat-domain-security.yml
summary_line: DMARC
tags:
- Company
---
