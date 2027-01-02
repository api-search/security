---
api_specs:
- filename: rezee-app-openapi-generated.yml
  format: yaml
  label: Rezee API
  slug: rezee-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezee-app/openapi/_ae-authored/rezee-app-openapi-generated.yml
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
  domain: rezee.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 22:14:59 2027 GMT
  host: rezee.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.rezee.app
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rezee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rezee, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Rezee
provider_slug: rezee-app
slug: rezee-app-domain-security
source_filename: rezee-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rezee.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 22:14:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.rezee.app\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: rezee.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rezee-app/security/rezee-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Collaboration
- Project Management
- Software-as-a-Service
- Productivity
---
