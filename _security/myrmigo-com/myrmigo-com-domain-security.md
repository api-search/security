---
api_specs:
- filename: myrmigo-com-agent-api-openapi.yml
  format: yaml
  label: Myrmigo Agent API
  slug: myrmigo-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myrmigo-com/openapi/myrmigo-com-agent-api-openapi.yml
- filename: myrmigo-com-healthz-api-openapi.yml
  format: yaml
  label: Myrmigo Healthz API
  slug: myrmigo-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myrmigo-com/openapi/myrmigo-com-healthz-api-openapi.yml
- filename: myrmigo-com-owner-api-openapi.yml
  format: yaml
  label: Myrmigo Owner API
  slug: myrmigo-com-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myrmigo-com/openapi/myrmigo-com-owner-api-openapi.yml
- filename: myrmigo-com-reference-api-openapi.yml
  format: yaml
  label: Myrmigo Reference API
  slug: myrmigo-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myrmigo-com/openapi/myrmigo-com-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: myrmigo.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 20:17:13 2027 GMT
  host: myrmigo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 23:51:05 2027 GMT
  host: mcp.myrmigo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Myrmigo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Myrmigo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Myrmigo
provider_slug: myrmigo-com
slug: myrmigo-com-domain-security
source_filename: myrmigo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: myrmigo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 20:17:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.myrmigo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:51:05 2027 GMT\n  hsts: null\ndomains:\n- domain: myrmigo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/myrmigo-com/security/myrmigo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Automation
- Private Beta
- Navigation
- Platform
---
