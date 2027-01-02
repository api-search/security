---
description: ''
domains:
- bimi: false
  caa:
  - oschina.net-38a6d2f2a9a.baiduads.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: oschina.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: www.oschina.net
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Opensourcechina Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Opensourcechina, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Opensourcechina
provider_slug: opensourcechina
slug: opensourcechina-domain-security
source_filename: opensourcechina-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.oschina.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: oschina.net\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - oschina.net-38a6d2f2a9a.baiduads.com.\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opensourcechina/security/opensourcechina-domain-security.yml
summary_line: DNSSEC
tags:
- Company
---
