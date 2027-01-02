---
api_specs:
- filename: teammates-assign-api-openapi.yml
  format: yaml
  label: Teammates Assign API
  slug: teammates-assign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teammates/openapi/teammates-assign-api-openapi.yml
- filename: teammates-assignment-api-openapi.yml
  format: yaml
  label: Teammates Assignment API
  slug: teammates-assignment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teammates/openapi/teammates-assignment-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: teammates.work
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- host: teammates.work
  https: false
  https_record:
    present: false
- cert_expires: Feb 15 11:24:53 2027 GMT
  host: docs.teammates.work
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.teammates.work
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''api.teammat'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Teammates Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teammates, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Teammates
provider_slug: teammates
slug: teammates-domain-security
source_filename: teammates-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teammates.work\n  https_record:\n    present: false\n  https: false\n- host: docs.teammates.work\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:24:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.teammates.work\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''api.teammat'\n  hsts: null\ndomains:\n- domain: teammates.work\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teammates/security/teammates-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- B2B
- Artificial Intelligence
- AI Agents
- Virtual Workforce
- Automation
- Productivity
- Software-as-a-Service
- MCP
---
