---
api_specs:
- filename: cherre-auth-api-openapi.yml
  format: yaml
  label: Cherre Auth API
  slug: cherre-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherre/openapi/cherre-auth-api-openapi.yml
- filename: cherre-graph-ql-api-openapi.yml
  format: yaml
  label: Cherre Graph QL API
  slug: cherre-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherre/openapi/cherre-graph-ql-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cherre.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  9 00:30:43 2027 GMT
  host: www.cherre.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 00:30:17 2027 GMT
  host: cherre.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.cherre.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cherre Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cherre, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cherre
provider_slug: cherre
slug: cherre-domain-security
source_filename: cherre-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cherre.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:30:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: cherre.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 00:30:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.cherre.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cherre.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cherre/security/cherre-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Property Intelligence
- Data Integration
- Knowledge Graph
- GraphQL
---
