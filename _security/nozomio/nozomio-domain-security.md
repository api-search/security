---
api_specs:
- filename: nozomio-oracle-api-openapi.yml
  format: yaml
  label: Nozomio Labs Oracle API
  slug: nozomio-oracle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nozomio/openapi/nozomio-oracle-api-openapi.yml
- filename: nozomio-v2-api-api-openapi.yml
  format: yaml
  label: Nozomio Labs V2 API
  slug: nozomio-v2-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nozomio/openapi/nozomio-v2-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nozomio.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 12:13:47 2027 GMT
  host: www.nozomio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nozomio Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nozomio Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nozomio Labs
provider_slug: nozomio
slug: nozomio-domain-security
source_filename: nozomio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nozomio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 12:13:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: nozomio.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nozomio/security/nozomio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Developer Tools
- Agentic Search
- Context
- MCP
- Y Combinator
---
