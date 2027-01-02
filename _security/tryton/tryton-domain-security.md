---
api_specs:
- filename: openapi.yaml
  format: yaml
  label: Tryton REST API
  slug: tryton-rest-api
  spec_type: OpenAPI
  url: https://docs.tryton.org/latest/
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tryton.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 01:28:43 2027 GMT
  host: www.tryton.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 23:19:53 2027 GMT
  host: discuss.tryton.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tryton Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tryton, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tryton
provider_slug: tryton
slug: tryton-domain-security
source_filename: tryton-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tryton.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 01:28:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: discuss.tryton.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:19:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tryton.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tryton/security/tryton-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ERP
- Accounting
- Inventory
- Sales
- Purchasing
- Production
- Project Management
- Open Source
---
