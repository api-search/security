---
api_specs:
- filename: hostkey-ru-openapi-generated.yml
  format: yaml
  label: HOSTKEY API
  slug: hostkey-ru-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hostkey-ru/openapi/_ae-authored/hostkey-ru-openapi-generated.yml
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
  domain: hostkey.ru
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun  7 09:36:50 2027 GMT
  host: hostkey.ru
  hsts: true
  hsts_max_age: 16000000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  7 09:36:50 2027 GMT
  host: invapi.hostkey.ru
  hsts: true
  hsts_max_age: 16000000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HOSTKEY Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HOSTKEY, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HOSTKEY
provider_slug: hostkey-ru
slug: hostkey-ru-domain-security
source_filename: hostkey-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hostkey.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 09:36:50 2027 GMT\n  hsts: true\n  hsts_max_age: 16000000\n- host: invapi.hostkey.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 09:36:50 2027 GMT\n  hsts: true\n  hsts_max_age: 16000000\ndomains:\n- domain: hostkey.ru\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hostkey-ru/security/hostkey-ru-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Hosting
- Cloud
- Servers
- Dedicated
- VPS
---
