---
api_specs:
- filename: modusbox-orca-contract-notice.yml
  format: yaml
  label: PortX ORCA (Open Reusable Core API)
  slug: portx-orca-open-reusable-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modusbox/openapi/modusbox-orca-contract-notice.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: portx.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - openai
  - slack
hosts:
- cert_expires: Jan 31 15:04:13 2027 GMT
  host: portx.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 18:10:17 2027 GMT
  host: orca-docs.portx.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.portx.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ModusBox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ModusBox, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ModusBox
provider_slug: modusbox
slug: modusbox-domain-security
source_filename: modusbox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: portx.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:04:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: orca-docs.portx.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 18:10:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.portx.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: portx.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modusbox/security/modusbox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Banking
- Core Banking
- Credit Union
- Financial Services
- Integration
- iPaaS
- Payments
- ISO 20022
- Open Banking
- Data
---
