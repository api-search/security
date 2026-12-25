---
api_specs:
- filename: wavelength-openapi-generated.yml
  format: yaml
  label: Wavelength External API
  slug: wavelength-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelength/openapi/_ae-authored/wavelength-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wavelength.cx
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 07:11:46 2027 GMT
  host: wavelength.cx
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
name: Wavelength Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wavelength, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Wavelength
provider_slug: wavelength
slug: wavelength-domain-security
source_filename: wavelength-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wavelength.cx\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 07:11:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wavelength.cx\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wavelength/security/wavelength-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- CRM
- Customer Success
- Artificial Intelligence
- Revenue Intelligence
- Post-Sales
- AI Agents
- Customer Data
---
