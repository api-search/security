---
api_specs:
- filename: apiempresas-openapi.yml
  format: yaml
  label: APIEmpresas API
  slug: apiempresas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiempresas/openapi/apiempresas-openapi.yml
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
  domain: apiempresas.es
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 29 19:10:19 2027 GMT
  host: apiempresas.es
  hsts: null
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
name: APIEmpresas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for APIEmpresas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: APIEmpresas
provider_slug: apiempresas
slug: apiempresas-domain-security
source_filename: apiempresas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apiempresas.es\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:10:19 2027 GMT\n  hsts: null\ndomains:\n- domain: apiempresas.es\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apiempresas/security/apiempresas-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Company Data
- Risk Assessment
- Spanish
- KYB
- Business Registry
- Sanctions Screening
- Public Procurement
- MCP
---
