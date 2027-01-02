---
api_specs:
- filename: wowsql-com-openapi-generated.yml
  format: yaml
  label: WoWSQL Technologies Private Limited API
  slug: wowsql-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wowsql-com/openapi/_ae-authored/wowsql-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wowsql.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 19 06:38:40 2027 GMT
  host: wowsql.com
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
name: WoWSQL Technologies Private Limited Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WoWSQL Technologies Private Limited, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WoWSQL Technologies Private Limited
provider_slug: wowsql-com
slug: wowsql-com-domain-security
source_filename: wowsql-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wowsql.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:38:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wowsql.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wowsql-com/security/wowsql-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- BaaS
- PostgreSQL
- Backend
- Indian
- Supabase-alternative
---
