---
api_specs:
- filename: socialdatax-com-default-api-openapi.yml
  format: yaml
  label: socialdatax-com 互动列表 API
  slug: socialdatax-com-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialdatax-com/openapi/socialdatax-com-default-api-openapi.yml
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
  domain: socialdatax.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 05:22:04 2027 GMT
  host: socialdatax.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Dec 24 02:59:59 2026 GMT
  host: mcp.socialdatax.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: socialdatax-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for socialdatax-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: socialdatax-com
provider_slug: socialdatax-com
slug: socialdatax-com-domain-security
source_filename: socialdatax-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialdatax.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 31 05:22:04 2027 GMT\n  hsts: false\n- host: mcp.socialdatax.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 24 02:59:59 2026 GMT\n  hsts: null\ndomains:\n- domain: socialdatax.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialdatax-com/security/socialdatax-com-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
- Social Media
- Data Integration
- Artificial Intelligence
---
