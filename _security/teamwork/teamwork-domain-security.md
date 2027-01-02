---
api_specs:
- filename: teamwork-activity-api-openapi.yml
  format: yaml
  label: Teamwork.com Activity API
  slug: teamwork-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamwork/openapi/teamwork-activity-api-openapi.yml
- filename: teamwork-projects-api-openapi.yml
  format: yaml
  label: Teamwork.com Projects API
  slug: teamwork-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamwork/openapi/teamwork-projects-api-openapi.yml
- filename: teamwork-tasks-api-openapi.yml
  format: yaml
  label: Teamwork.com Tasks API
  slug: teamwork-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamwork/openapi/teamwork-tasks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: teamwork.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - cisco
  - google
  - hubspot
  - openai
  - stripe
hosts:
- cert_expires: May 30 15:03:15 2027 GMT
  host: www.teamwork.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 04:03:26 2027 GMT
  host: apidocs.teamwork.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Teamwork.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teamwork.com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Teamwork.com
provider_slug: teamwork
slug: teamwork-domain-security
source_filename: teamwork-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.teamwork.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 15:03:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.teamwork.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 04:03:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: teamwork.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - cisco\n  - google\n  - hubspot\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teamwork/security/teamwork-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Project Management
- Client Services
- Task Management
- Time Tracking
- Collaboration
- Professional Services Automation
- A2A
---
