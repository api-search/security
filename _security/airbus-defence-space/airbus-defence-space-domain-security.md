---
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
  domain: airbus.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - cisco
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Mar  2 14:41:55 2027 GMT
  host: www.airbus.com
  hsts: true
  hsts_max_age: 1000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Airbus Defence & Space Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airbus Defence & Space, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Airbus Defence & Space
provider_slug: airbus-defence-space
slug: airbus-defence-space-domain-security
source_filename: airbus-defence-space-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.airbus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:41:55 2027 GMT\n  hsts: true\n  hsts_max_age: 1000\ndomains:\n- domain: airbus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airbus-defence-space/security/airbus-defence-space-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
