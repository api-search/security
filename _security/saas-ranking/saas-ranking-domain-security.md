---
api_specs:
- filename: saas-ranking-openapi.yml
  format: yaml
  label: SaaS Ranking API
  slug: saas-ranking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saas-ranking/openapi/saas-ranking-openapi.yml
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
  domain: saas-ranking.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 13:27:37 2027 GMT
  host: saas-ranking.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SaaS Ranking Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SaaS Ranking, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SaaS Ranking
provider_slug: saas-ranking
slug: saas-ranking-domain-security
source_filename: saas-ranking-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saas-ranking.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 13:27:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: saas-ranking.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saas-ranking/security/saas-ranking-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Transparency
- Software-as-a-Service
- Open Data
- Rankings
- MCP
---
