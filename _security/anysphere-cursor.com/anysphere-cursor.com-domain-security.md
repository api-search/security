---
api_specs:
- filename: anysphere-cursor.com-originservice-api-openapi.yml
  format: yaml
  label: Anysphere Cursor.com Origin Service API
  slug: anysphere-cursor.com-originservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anysphere-cursor.com/openapi/anysphere-cursor.com-originservice-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cursor.com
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
  - docusign
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Jan 25 10:27:34 2027 GMT
  host: cursor.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: api.cursor.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Anysphere Cursor.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anysphere Cursor.com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Anysphere Cursor.com
provider_slug: anysphere-cursor.com
slug: anysphere-cursor.com-domain-security
source_filename: anysphere-cursor.com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cursor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:27:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.cursor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: cursor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anysphere-cursor.com/security/anysphere-cursor.com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Coding
- Development Tools
- Cloud Agents
- CLI
- Enterprise Software
---
