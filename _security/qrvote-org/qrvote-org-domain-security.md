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
- caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-11-22'
    index:
    - alpn:
      - mcp
      - h2
      target: mcp.qrvote.org
    published: true
  dnssec: true
  domain: qrvote.org
  spf: true
hosts:
- cert_expires: Dec 27 13:16:45 2026 GMT
  host: qrvote.org
  hsts: true
  hsts_max_age: 31536000
  https: true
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
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qrvote.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 13:16:45 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: qrvote.org\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: true\n    index:\n    - target: mcp.qrvote.org\n      alpn:\n      - mcp\n      - h2\n    agents: []\n"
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
