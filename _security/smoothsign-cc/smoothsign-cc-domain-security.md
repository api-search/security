---
api_specs:
- filename: smoothsign-cc-documents-api-openapi.yml
  format: yaml
  label: SmoothSign Documents API
  slug: smoothsign-cc-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smoothsign-cc/openapi/smoothsign-cc-documents-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smoothsign.cc
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 16:37:48 2027 GMT
  host: smoothsign.cc
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SmoothSign Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SmoothSign, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SmoothSign
provider_slug: smoothsign-cc
slug: smoothsign-cc-domain-security
source_filename: smoothsign-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smoothsign.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 16:37:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: smoothsign.cc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smoothsign-cc/security/smoothsign-cc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Digital Signing
- Email Signing
- SMS Verification
---
