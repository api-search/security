---
api_specs:
- filename: wild-moose-playbook-execution-api-openapi.yml
  format: yaml
  label: Wild Moose Playbook Execution API
  slug: wild-moose-playbook-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wild-moose/openapi/wild-moose-playbook-execution-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wildmoose.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Jan 25 05:14:04 2027 GMT
  host: wildmoose.ai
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
name: Wild Moose Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wild Moose, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wild Moose
provider_slug: wild-moose
slug: wild-moose-domain-security
source_filename: wild-moose-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wildmoose.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 05:14:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wildmoose.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wild-moose/security/wild-moose-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI SRE
- Incident Response
- Observability
- Root Cause Analysis
- DevOps
- Artificial Intelligence
- Alerting
---
