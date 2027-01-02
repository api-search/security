---
api_specs:
- filename: netalertx-openapi-generated.yml
  format: yaml
  label: NetAlertX API
  slug: netalertx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netalertx/openapi/_ae-authored/netalertx-openapi-generated.yml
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
  domain: netalertx.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 11:25:29 2027 GMT
  host: netalertx.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 07:31:17 2027 GMT
  host: docs.netalertx.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NetAlertX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NetAlertX, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: NetAlertX
provider_slug: netalertx
slug: netalertx-domain-security
source_filename: netalertx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: netalertx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 11:25:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.netalertx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 07:31:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: netalertx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netalertx/security/netalertx-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Network Monitoring
- Asset Discovery
- Home Automation
- Open Source
- Self-Hosted
---
