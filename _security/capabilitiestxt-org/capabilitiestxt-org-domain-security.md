---
api_specs:
- filename: capabilitiestxt-org-openapi-generated.yml
  format: yaml
  label: Project Auxo, Inc. API
  slug: capabilitiestxt-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capabilitiestxt-org/openapi/_ae-authored/capabilitiestxt-org-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: capabilitiestxt.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 25 10:00:17 2027 GMT
  host: capabilitiestxt.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 08:50:49 2027 GMT
  host: www.capabilitiestxt.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Project Auxo, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Project Auxo, Inc., probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Project Auxo, Inc.
provider_slug: capabilitiestxt-org
slug: capabilitiestxt-org-domain-security
source_filename: capabilitiestxt-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: capabilitiestxt.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:00:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.capabilitiestxt.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 08:50:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: capabilitiestxt.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capabilitiestxt-org/security/capabilitiestxt-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- capabilities.txt
- open convention
- Agentic Web
- Discovery
- Project Auxo
---
