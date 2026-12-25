---
api_specs:
- filename: shasta-health-eligibility-api-openapi.yml
  format: yaml
  label: Shasta Health Eligibility API
  slug: shasta-health-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shasta-health/openapi/shasta-health-eligibility-api-openapi.yml
- filename: shasta-health-leads-api-openapi.yml
  format: yaml
  label: Shasta Health Leads API
  slug: shasta-health-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shasta-health/openapi/shasta-health-leads-api-openapi.yml
- filename: shasta-health-webhooks-api-openapi.yml
  format: yaml
  label: Shasta Health Webhooks API
  slug: shasta-health-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shasta-health/openapi/shasta-health-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shasta.health
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 23 14:52:18 2027 GMT
  host: www.shasta.health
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
name: Shasta Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shasta Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Shasta Health
provider_slug: shasta-health
slug: shasta-health-domain-security
source_filename: shasta-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shasta.health\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 14:52:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: shasta.health\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shasta-health/security/shasta-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- AI Agents
- Patient Access
- Insurance Eligibility
- Prior Authorization
- Physical Therapy
- Y Combinator
---
