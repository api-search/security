---
api_specs:
- filename: xiaoman-companies-api-openapi.yml
  format: yaml
  label: OKKI Go Companies API
  slug: xiaoman-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaoman/openapi/xiaoman-companies-api-openapi.yml
- filename: xiaoman-contacts-api-openapi.yml
  format: yaml
  label: OKKI Go Contacts API
  slug: xiaoman-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaoman/openapi/xiaoman-contacts-api-openapi.yml
- filename: xiaoman-credits-api-openapi.yml
  format: yaml
  label: OKKI Go Credits API
  slug: xiaoman-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaoman/openapi/xiaoman-credits-api-openapi.yml
- filename: xiaoman-default-api-openapi.yml
  format: yaml
  label: Xiaoman (OKKI CRM) 产品 API
  slug: xiaoman-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaoman/openapi/xiaoman-default-api-openapi.yml
- filename: xiaoman-emails-api-openapi.yml
  format: yaml
  label: OKKI Go Emails API
  slug: xiaoman-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaoman/openapi/xiaoman-emails-api-openapi.yml
- filename: xiaoman-s7-1-api-openapi.yml
  format: yaml
  label: Xiaoman (OKKI CRM) s7.1 API
  slug: xiaoman-s7-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaoman/openapi/xiaoman-s7-1-api-openapi.yml
- filename: xiaoman-dev-ops-api-openapi.yml
  format: yaml
  label: Xiaoman (OKKI) Dev Ops API
  slug: xiaoman-dev-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xiaoman/openapi/xiaoman-dev-ops-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xiaoman.cn
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: okki.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
hosts:
- cert_expires: Jun 10 08:27:26 2027 GMT
  host: xiaoman.cn
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 28 00:27:56 2027 GMT
  host: go.okki.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 10 08:27:26 2027 GMT
  host: open.xiaoman.cn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Xiaoman (OKKI) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xiaoman (OKKI), probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Xiaoman (OKKI)
provider_slug: xiaoman
slug: xiaoman-domain-security
source_filename: xiaoman-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xiaoman.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 10 08:27:26 2027 GMT\n  hsts: null\n- host: go.okki.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 00:27:56 2027 GMT\n  hsts: false\n- host: open.xiaoman.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 10 08:27:26 2027 GMT\n  hsts: false\ndomains:\n- domain: xiaoman.cn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: okki.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xiaoman/security/xiaoman-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
- CRM
- Foreign Trade
- B2B
- Sales
- Prospecting
- Email Marketing
- AI Agents
- China
- Alibaba
---
