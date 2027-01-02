---
api_specs:
- filename: kessen-maschinenbau-de-anfrage-api-openapi.yml
  format: yaml
  label: Kessen Maschinenbau Anfrage API
  slug: kessen-maschinenbau-de-anfrage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kessen-maschinenbau-de/openapi/kessen-maschinenbau-de-anfrage-api-openapi.yml
- filename: kessen-maschinenbau-de-maschinen-api-openapi.yml
  format: yaml
  label: Kessen Maschinenbau Maschinen API
  slug: kessen-maschinenbau-de-maschinen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kessen-maschinenbau-de/openapi/kessen-maschinenbau-de-maschinen-api-openapi.yml
- filename: kessen-maschinenbau-de-profil-api-openapi.yml
  format: yaml
  label: Kessen Maschinenbau Profil API
  slug: kessen-maschinenbau-de-profil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kessen-maschinenbau-de/openapi/kessen-maschinenbau-de-profil-api-openapi.yml
- filename: kessen-maschinenbau-de-status-api-openapi.yml
  format: yaml
  label: Kessen Maschinenbau Status API
  slug: kessen-maschinenbau-de-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kessen-maschinenbau-de/openapi/kessen-maschinenbau-de-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: www.kessen-maschinenbau.de
    published: true
  dnssec: true
  dnssec_validated: true
  domain: kessen-maschinenbau.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 01:08:50 2027 GMT
  host: kessen-maschinenbau.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 01:08:50 2027 GMT
  host: www.kessen-maschinenbau.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kessen Maschinenbau Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kessen Maschinenbau, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Kessen Maschinenbau
provider_slug: kessen-maschinenbau-de
slug: kessen-maschinenbau-de-domain-security
source_filename: kessen-maschinenbau-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kessen-maschinenbau.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 01:08:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.kessen-maschinenbau.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 01:08:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kessen-maschinenbau.de\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.kessen-maschinenbau.de\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/kessen-maschinenbau-de/security/kessen-maschinenbau-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Manufacturing
- Food Industry
- Machinery
- Engineering
- Custom Solutions
---
