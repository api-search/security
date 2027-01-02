---
api_specs:
- filename: quantumbears-is-microapi-api-openapi.yml
  format: yaml
  label: Quantum Bear Systems Microapi API
  slug: quantumbears-is-microapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumbears-is/openapi/quantumbears-is-microapi-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quantumbears.is
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  6 02:39:29 2027 GMT
  host: quantumbears.is
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quantum Bear Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quantum Bear Systems, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Quantum Bear Systems
provider_slug: quantumbears-is
slug: quantumbears-is-domain-security
source_filename: quantumbears-is-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quantumbears.is\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 02:39:29 2027 GMT\n  hsts: false\ndomains:\n- domain: quantumbears.is\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quantumbears-is/security/quantumbears-is-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- International
- Commerce
- Brokerage
- API
---
