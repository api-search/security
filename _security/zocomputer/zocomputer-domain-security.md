---
api_specs:
- filename: zocomputer-ai-api-openapi.yml
  format: yaml
  label: Zocomputer AI API
  slug: zocomputer-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocomputer/openapi/zocomputer-ai-api-openapi.yml
- filename: zocomputer-personas-api-openapi.yml
  format: yaml
  label: Zocomputer Personas API
  slug: zocomputer-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zocomputer/openapi/zocomputer-personas-api-openapi.yml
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
  domain: zo.computer
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 13:04:40 2027 GMT
  host: api.zo.computer
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zocomputer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zocomputer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zocomputer
provider_slug: zocomputer
slug: zocomputer-domain-security
source_filename: zocomputer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.zo.computer\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 13:04:40 2027 GMT\n  hsts: null\ndomains:\n- domain: zo.computer\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zocomputer/security/zocomputer-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
