---
api_specs:
- filename: virtualeconomyindex-com-games-api-openapi.yml
  format: yaml
  label: Virtual Economy Index Games API
  slug: virtualeconomyindex-com-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtualeconomyindex-com/openapi/virtualeconomyindex-com-games-api-openapi.yml
- filename: virtualeconomyindex-com-indexes-api-openapi.yml
  format: yaml
  label: Virtual Economy Index Indexes API
  slug: virtualeconomyindex-com-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtualeconomyindex-com/openapi/virtualeconomyindex-com-indexes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: virtualeconomyindex.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 14:24:48 2027 GMT
  host: virtualeconomyindex.com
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
name: Virtual Economy Index Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Virtual Economy Index, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Virtual Economy Index
provider_slug: virtualeconomyindex-com
slug: virtualeconomyindex-com-domain-security
source_filename: virtualeconomyindex-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: virtualeconomyindex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 14:24:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: virtualeconomyindex.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/virtualeconomyindex-com/security/virtualeconomyindex-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Gaming
- Prices
- Market Data
- Index
- Virtual Goods
- Counter-Strike 2
- Open Data
---
