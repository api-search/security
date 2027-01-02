---
api_specs:
- filename: equalweb-openapi-generated.yml
  format: yaml
  label: EqualWeb API
  slug: equalweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equalweb/openapi/_ae-authored/equalweb-openapi-generated.yml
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
  domain: equalweb.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 10:05:31 2027 GMT
  host: www.equalweb.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.equalweb.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: EqualWeb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EqualWeb, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: EqualWeb
provider_slug: equalweb
slug: equalweb-domain-security
source_filename: equalweb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.equalweb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 10:05:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.equalweb.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: equalweb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/equalweb/security/equalweb-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Accessibility
- Artificial Intelligence
- Compliance
- Software-as-a-Service
---
