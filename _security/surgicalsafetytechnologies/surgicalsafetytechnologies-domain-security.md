---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: surgicalsafety.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
  - openai
hosts:
- cert_expires: Jul  1 11:38:57 2027 GMT
  host: surgicalsafety.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aimbient (formerly Surgical Safety Technologies) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aimbient (formerly Surgical Safety Technologies), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Aimbient (formerly Surgical Safety Technologies)
provider_slug: surgicalsafetytechnologies
slug: surgicalsafetytechnologies-domain-security
source_filename: surgicalsafetytechnologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: surgicalsafety.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 11:38:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: surgicalsafety.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/surgicalsafetytechnologies/security/surgicalsafetytechnologies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
