---
api_specs:
- filename: transport-for-sweden-openapi-generated.yml
  format: yaml
  label: Transport for Sweden API
  slug: transport-for-sweden-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transport-for-sweden/openapi/_ae-authored/transport-for-sweden-openapi-generated.yml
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
  domain: trafiklab.se
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 10:48:38 2027 GMT
  host: www.trafiklab.se
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Transport for Sweden Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Transport for Sweden, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Transport for Sweden
provider_slug: transport-for-sweden
slug: transport-for-sweden-domain-security
source_filename: transport-for-sweden-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trafiklab.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 10:48:38 2027 GMT\n  hsts: false\ndomains:\n- domain: trafiklab.se\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transport-for-sweden/security/transport-for-sweden-domain-security.yml
summary_line: TLSv1.3
tags:
- Transportation
- Public APIs
- Open Data
- Mobility
- Sweden
---
