---
api_specs:
- filename: chorus-pro-openapi-generated.yml
  format: yaml
  label: Chorus Pro API
  slug: chorus-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chorus-pro/openapi/_ae-authored/chorus-pro-openapi-generated.yml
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
  dnssec_validated: true
  domain: gouv.fr
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
hosts:
- cert_expires: Jun 28 08:14:59 2027 GMT
  host: chorus-pro.gouv.fr
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  1 14:16:21 2027 GMT
  host: www.data.gouv.fr
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Chorus Pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chorus Pro, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Chorus Pro
provider_slug: chorus-pro
slug: chorus-pro-domain-security
source_filename: chorus-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chorus-pro.gouv.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 28 08:14:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.data.gouv.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:16:21 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: gouv.fr\n  dnssec: false\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chorus-pro/security/chorus-pro-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Payments
- Public Sector
- France
- E-Invoicing
---
