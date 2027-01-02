---
api_specs:
- filename: mrkeyoor-com-openapi-generated.yml
  format: yaml
  label: mrkeyoor-com API
  slug: mrkeyoor-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrkeyoor-com/openapi/_ae-authored/mrkeyoor-com-openapi-generated.yml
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
  domain: mrkeyoor.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - lb.northflank.com.
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: northflank.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - postman
hosts:
- cert_expires: Feb 26 09:01:26 2027 GMT
  host: mrkeyoor.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 14:59:12 2027 GMT
  host: northflank.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: mrkeyoor-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mrkeyoor-com, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: mrkeyoor-com
provider_slug: mrkeyoor-com
slug: mrkeyoor-com-domain-security
source_filename: mrkeyoor-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mrkeyoor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:01:26 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: northflank.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 14:59:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: mrkeyoor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: northflank.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - lb.northflank.com.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - postman\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mrkeyoor-com/security/mrkeyoor-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Open Source
- Reviews
- Benchmarks
- Developer News
---
