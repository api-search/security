---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: yinhehangtian.cn
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: yinhehangtian.cn
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 银河航天 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 银河航天, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: 银河航天
provider_slug: galaxyspace
slug: galaxyspace-domain-security
source_filename: galaxyspace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yinhehangtian.cn\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: yinhehangtian.cn\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/galaxyspace/security/galaxyspace-domain-security.yml
summary_line: DNSSEC
tags:
- Company
---
