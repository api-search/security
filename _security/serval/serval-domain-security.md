---
api_specs:
- filename: serval-auth-api-api-openapi.yml
  format: yaml
  label: Serval Auth API
  slug: serval-auth-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serval/openapi/serval-auth-api-api-openapi.yml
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
  domain: serval.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - slack
  - zoom
hosts:
- cert_expires: Jan 25 10:43:40 2027 GMT
  host: www.serval.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 05:12:44 2027 GMT
  host: docs.serval.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: public.api.serval.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Serval Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Serval, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Serval
provider_slug: serval
slug: serval-domain-security
source_filename: serval-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.serval.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:43:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.serval.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 05:12:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: public.api.serval.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: serval.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/serval/security/serval-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- ITSM
- Help Desk
- Workflow Automation
- AI Agents
- Identity and Access Management
- Employee Support
- Ticketing
---
