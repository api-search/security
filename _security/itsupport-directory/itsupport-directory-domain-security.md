---
api_specs:
- filename: itsupport-directory-v1-openapi.json
  format: json
  label: IT Support Directory API V1 API
  slug: it-support-directory-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsupport-directory/openapi/_original/itsupport-directory-v1-openapi.json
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
  domain: itsupport.directory
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  1 20:09:33 2027 GMT
  host: itsupport.directory
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IT Support Directory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IT Support Directory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: IT Support Directory
provider_slug: itsupport-directory
slug: itsupport-directory-domain-security
source_filename: itsupport-directory-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: itsupport.directory\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:09:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: itsupport.directory\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/itsupport-directory/security/itsupport-directory-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IT Support
- Directory
- United Kingdom
- Managed Service
- Reviews
---
