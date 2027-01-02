---
api_specs:
- filename: invio-co-nz-openapi-generated.yml
  format: yaml
  label: Invio API
  slug: invio-co-nz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invio-co-nz/openapi/_ae-authored/invio-co-nz-openapi-generated.yml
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
  domain: invio.co.nz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 03:27:51 2027 GMT
  host: invio.co.nz
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 07:52:35 2027 GMT
  host: www.invio.co.nz
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Invio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Invio, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Invio
provider_slug: invio-co-nz
slug: invio-co-nz-domain-security
source_filename: invio-co-nz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: invio.co.nz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 03:27:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: www.invio.co.nz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 07:52:35 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: invio.co.nz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/invio-co-nz/security/invio-co-nz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Invoicing
- NZ
- Software-as-a-Service
- Small Business
- Fintech
---
