---
api_specs:
- filename: repage-app-openapi-generated.yml
  format: yaml
  label: Repage API
  slug: repage-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repage-app/openapi/_ae-authored/repage-app-openapi-generated.yml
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
  domain: repage.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 11 13:58:32 2027 GMT
  host: www.repage.app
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
name: Repage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Repage, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Repage
provider_slug: repage-app
slug: repage-app-domain-security
source_filename: repage-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.repage.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 13:58:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: repage.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/repage-app/security/repage-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Documents
- Collaboration
- AI Integration
- Productivity
---
