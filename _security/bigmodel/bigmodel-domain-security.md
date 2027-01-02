---
description: ''
domains:
- bimi: false
  caa:
  - bigmodel.cn.3zgh890tcfsw.c.yundunwaf4.com.
  - gtm-cn-pe33j8wvv01.gtm-a4b8.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bigmodel.cn
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: bigmodel.cn
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zhipu AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zhipu AI, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Zhipu AI
provider_slug: bigmodel
slug: bigmodel-domain-security
source_filename: bigmodel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bigmodel.cn\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: bigmodel.cn\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - bigmodel.cn.3zgh890tcfsw.c.yundunwaf4.com.\n  - gtm-cn-pe33j8wvv01.gtm-a4b8.com.\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bigmodel/security/bigmodel-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
