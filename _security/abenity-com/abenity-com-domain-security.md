---
api_specs:
- filename: abenity-com-openapi-generated.yml
  format: yaml
  label: Abenity Member API
  slug: member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abenity-com/openapi/_ae-authored/abenity-com-openapi-generated.yml
- filename: abenity-com-openapi-generated.yml
  format: yaml
  label: Abenity Perks API
  slug: perks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abenity-com/openapi/_ae-authored/abenity-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: abenity.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May  8 23:59:59 2027 GMT
  host: abenity.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Abenity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Abenity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Abenity
provider_slug: abenity-com
slug: abenity-com-domain-security
source_filename: abenity-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abenity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: abenity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abenity-com/security/abenity-com-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Employee Perks
- Discounts
- Employee Benefits
- Customer Loyalty
- Single Sign-On
- Rewards
---
