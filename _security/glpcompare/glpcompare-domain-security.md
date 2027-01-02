---
api_specs:
- filename: glpcompare-medications-api-openapi.yml
  format: yaml
  label: GLPcompare Medications API
  slug: glpcompare-medications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glpcompare/openapi/glpcompare-medications-api-openapi.yml
- filename: glpcompare-prices-api-openapi.yml
  format: yaml
  label: GLPcompare Prices API
  slug: glpcompare-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glpcompare/openapi/glpcompare-prices-api-openapi.yml
- filename: glpcompare-sellers-api-openapi.yml
  format: yaml
  label: GLPcompare Sellers API
  slug: glpcompare-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glpcompare/openapi/glpcompare-sellers-api-openapi.yml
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
  domain: glpcompare.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 14:34:07 2027 GMT
  host: glpcompare.co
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
name: GLPcompare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GLPcompare, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: GLPcompare
provider_slug: glpcompare
slug: glpcompare-domain-security
source_filename: glpcompare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: glpcompare.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 14:34:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: glpcompare.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glpcompare/security/glpcompare-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- GLP-1
- Pricing
- Healthcare
- Free
- MCP
---
