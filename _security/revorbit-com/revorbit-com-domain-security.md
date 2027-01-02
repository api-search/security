---
api_specs:
- filename: revorbit-com-openapi-generated.yml
  format: yaml
  label: Revenue Orbit API
  slug: revorbit-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revorbit-com/openapi/_ae-authored/revorbit-com-openapi-generated.yml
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
  domain: revorbit.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb  2 10:29:01 2027 GMT
  host: revorbit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 10:29:01 2027 GMT
  host: api-docs.revorbit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 10:29:01 2027 GMT
  host: crm.revorbit.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Revenue Orbit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Revenue Orbit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Revenue Orbit
provider_slug: revorbit-com
slug: revorbit-com-domain-security
source_filename: revorbit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: revorbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 10:29:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.revorbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 10:29:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: crm.revorbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 10:29:01 2027 GMT\n  hsts: false\ndomains:\n- domain: revorbit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revorbit-com/security/revorbit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- Sales
- Automation
- Software-as-a-Service
- Revenue
---
