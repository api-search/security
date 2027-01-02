---
api_specs:
- filename: 2wpower-com-api-openapi.json
  format: json
  label: 2WinPower iGaming B2B Directory API API
  slug: 2winpower-igaming-b2b-directory-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2wpower-com/openapi/_original/2wpower-com-api-openapi.json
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
  domain: 2wpower.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 29 09:07:53 2027 GMT
  host: 2wpower.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
- cert_expires: Jan 29 09:07:53 2027 GMT
  host: api.2wpower.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: 2WinPower Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 2WinPower, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: 2WinPower
provider_slug: 2wpower-com
slug: 2wpower-com-domain-security
source_filename: 2wpower-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 2wpower.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 29 09:07:53 2027 GMT\n  hsts: false\n- host: api.2wpower.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 29 09:07:53 2027 GMT\n  hsts: false\ndomains:\n- domain: 2wpower.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/2wpower-com/security/2wpower-com-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- iGaming
- B2B
- Directory
---
