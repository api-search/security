---
api_specs:
- filename: nameshift-com-openapi-generated.yml
  format: yaml
  label: Nameshift API
  slug: nameshift-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nameshift-com/openapi/_ae-authored/nameshift-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nameshift.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
  - twilio
hosts:
- cert_expires: Mar 11 16:36:09 2027 GMT
  host: nameshift.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 20:33:14 2027 GMT
  host: dashboard.nameshift.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 11:48:22 2027 GMT
  host: api.nameshift.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nameshift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nameshift, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Nameshift
provider_slug: nameshift-com
slug: nameshift-com-domain-security
source_filename: nameshift-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nameshift.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 16:36:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: dashboard.nameshift.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 20:33:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.nameshift.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 11:48:22 2027 GMT\n  hsts: false\ndomains:\n- domain: nameshift.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/nameshift-com/security/nameshift-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Marketplace
- Domains
- Auctions
- E-Commerce
- Global
---
