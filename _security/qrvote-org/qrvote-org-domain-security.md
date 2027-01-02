---
api_specs:
- filename: qrvote-org-admin-api-openapi.yml
  format: yaml
  label: QRvote Admin API
  slug: qrvote-org-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrvote-org/openapi/qrvote-org-admin-api-openapi.yml
- filename: qrvote-org-c-api-openapi.yml
  format: yaml
  label: QRvote C API
  slug: qrvote-org-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrvote-org/openapi/qrvote-org-c-api-openapi.yml
- filename: qrvote-org-health-api-openapi.yml
  format: yaml
  label: QRvote Health API
  slug: qrvote-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrvote-org/openapi/qrvote-org-health-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      - h2
      target: mcp.qrvote.org
    published: true
  dnssec: true
  dnssec_validated: true
  domain: qrvote.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 13:44:32 2027 GMT
  host: qrvote.org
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QRvote Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QRvote, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: QRvote
provider_slug: qrvote-org
slug: qrvote-org-domain-security
source_filename: qrvote-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qrvote.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 13:44:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: qrvote.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.qrvote.org\n      alpn:\n      - mcp\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/qrvote-org/security/qrvote-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- QR Codes
- Voting
- Surveys
- Quizzes
- Scavenger Hunts
- Free
---
