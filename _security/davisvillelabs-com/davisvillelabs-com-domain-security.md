---
api_specs:
- filename: davisvillelabs-com-agent-api-openapi.yml
  format: yaml
  label: davisvillelabs-com Agent API
  slug: davisvillelabs-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/davisvillelabs-com/openapi/davisvillelabs-com-agent-api-openapi.yml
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
  domain: davisvillelabs.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 18:49:24 2027 GMT
  host: davisvillelabs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: analytics.davisvillelabs.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: davisvillelabs-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for davisvillelabs-com, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: davisvillelabs-com
provider_slug: davisvillelabs-com
slug: davisvillelabs-com-domain-security
source_filename: davisvillelabs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: davisvillelabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:49:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: analytics.davisvillelabs.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: davisvillelabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/davisvillelabs-com/security/davisvillelabs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software
- Artificial Intelligence
- Education
- Bitcoin
- Analytics
---
