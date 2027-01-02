---
api_specs:
- filename: milestone-openapi-generated.yml
  format: yaml
  label: Milestone API
  slug: milestone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milestone/openapi/_ae-authored/milestone-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "awstrust.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@mstone.ai"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mstone.ai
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
- cert_expires: Mar 12 16:05:19 2027 GMT
  host: mstone.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: events.mstone.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Milestone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Milestone, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Milestone
provider_slug: milestone
slug: milestone-domain-security
source_filename: milestone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mstone.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 16:05:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: events.mstone.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: mstone.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@mstone.ai\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/milestone/security/milestone-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Spend
- Agent Governance
- AI Productivity
- AI Governance
- KPI Dashboards
---
