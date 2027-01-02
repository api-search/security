---
api_specs:
- filename: ncua-findcubyradius-aspx-api-openapi.yml
  format: yaml
  label: National Credit Union Administration (NCUA) FindCUByRadius.aspx API
  slug: ncua-findcubyradius-aspx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncua/openapi/ncua-findcubyradius-aspx-api-openapi.yml
- filename: ncua-singleresult-aspx-api-openapi.yml
  format: yaml
  label: National Credit Union Administration (NCUA) SingleResult.aspx API
  slug: ncua-singleresult-aspx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncua/openapi/ncua-singleresult-aspx-api-openapi.yml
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
  domain: ncua.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jan 14 23:59:59 2027 GMT
  host: ncua.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 14 23:59:59 2027 GMT
  host: www.ncua.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 26 23:59:59 2027 GMT
  host: webapps2.ncua.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: National Credit Union Administration (NCUA) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Credit Union Administration (NCUA), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: National Credit Union Administration (NCUA)
provider_slug: ncua
slug: ncua-domain-security
source_filename: ncua-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ncua.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.ncua.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: webapps2.ncua.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ncua.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/ncua/security/ncua-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Credit Union
- Financial Data
- Call Reports
- Banking
- Regulatory Data
---
