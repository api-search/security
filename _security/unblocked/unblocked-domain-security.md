---
api_specs:
- filename: unblocked-answers-api-openapi.yml
  format: yaml
  label: Unblocked Answers API
  slug: unblocked-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unblocked/openapi/unblocked-answers-api-openapi.yml
- filename: unblocked-collections-api-openapi.yml
  format: yaml
  label: Unblocked Collections API
  slug: unblocked-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unblocked/openapi/unblocked-collections-api-openapi.yml
- filename: unblocked-documents-api-openapi.yml
  format: yaml
  label: Unblocked Documents API
  slug: unblocked-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unblocked/openapi/unblocked-documents-api-openapi.yml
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
  domain: getunblocked.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: getunblocked.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 11:53:15 2027 GMT
  host: docs.getunblocked.com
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
name: Unblocked Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unblocked, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Unblocked
provider_slug: unblocked
slug: unblocked-domain-security
source_filename: unblocked-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getunblocked.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: docs.getunblocked.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 11:53:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getunblocked.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unblocked/security/unblocked-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Developer Tools
- Artificial Intelligence
- Developer Experience
- Knowledge Management
- Code Review
- MCP
- AI Agents
- Context Engineering
- Search
---
