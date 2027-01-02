---
api_specs:
- filename: htmlweb-ru-json-api-openapi.yml
  format: yaml
  label: htmlweb-ru JSON API
  slug: htmlweb-ru-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/htmlweb-ru/openapi/htmlweb-ru-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: htmlweb.ru
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 16 23:19:40 2027 GMT
  host: htmlweb.ru
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 16 23:20:00 2027 GMT
  host: mcp.htmlweb.ru
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: htmlweb-ru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for htmlweb-ru, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: htmlweb-ru
provider_slug: htmlweb-ru
slug: htmlweb-ru-domain-security
source_filename: htmlweb-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: htmlweb.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 16 23:19:40 2027 GMT\n  hsts: false\n- host: mcp.htmlweb.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 16 23:20:00 2027 GMT\n  hsts: null\ndomains:\n- domain: htmlweb.ru\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/htmlweb-ru/security/htmlweb-ru-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Web
- Russia
- Data
- Utilities
---
