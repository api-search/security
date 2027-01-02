---
api_specs:
- filename: nimcoffee-com-default-api-openapi.yml
  format: yaml
  label: NiM Coffee 产品 API
  slug: nimcoffee-com-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nimcoffee-com/openapi/nimcoffee-com-default-api-openapi.yml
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
  domain: nimcoffee.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 19:02:09 2027 GMT
  host: nimcoffee.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 19:01:56 2027 GMT
  host: mcp.nimcoffee.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NiM Coffee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NiM Coffee, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: NiM Coffee
provider_slug: nimcoffee-com
slug: nimcoffee-com-domain-security
source_filename: nimcoffee-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nimcoffee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 19:02:09 2027 GMT\n  hsts: false\n- host: mcp.nimcoffee.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:01:56 2027 GMT\n  hsts: false\ndomains:\n- domain: nimcoffee.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nimcoffee-com/security/nimcoffee-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Coffee
- AI Platform
---
