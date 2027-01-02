---
api_specs:
- filename: himilcapital-com-openapi-generated.yml
  format: yaml
  label: Australian ABA Payment File Validator API
  slug: himilcapital-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/himilcapital-com/openapi/_ae-authored/himilcapital-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: himilcapital.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 19:28:18 2027 GMT
  host: himilcapital.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Australian ABA Payment File Validator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Australian ABA Payment File Validator, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Australian ABA Payment File Validator
provider_slug: himilcapital-com
slug: himilcapital-com-domain-security
source_filename: himilcapital-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: himilcapital.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:28:18 2027 GMT\n  hsts: null\ndomains:\n- domain: himilcapital.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/himilcapital-com/security/himilcapital-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
