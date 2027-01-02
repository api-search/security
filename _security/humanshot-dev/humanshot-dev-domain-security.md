---
api_specs:
- filename: humanshot-dev-api-openapi.json
  format: json
  label: Humanshot GEO Probe API API
  slug: humanshot-geo-probe-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanshot-dev/openapi/_original/humanshot-dev-api-openapi.json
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
  domain: humanshot.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 17:33:00 2027 GMT
  host: humanshot.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HumanShot GEO Probe API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HumanShot GEO Probe API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: HumanShot GEO Probe API
provider_slug: humanshot-dev
slug: humanshot-dev-domain-security
source_filename: humanshot-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: humanshot.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:33:00 2027 GMT\n  hsts: false\ndomains:\n- domain: humanshot.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/humanshot-dev/security/humanshot-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
