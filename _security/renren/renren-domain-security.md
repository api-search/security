---
description: ''
domains:
- bimi: false
  caa:
  - renren.com.eo.dnse0.com.
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: renren.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.renren.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Renren Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Renren, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Renren
provider_slug: renren
slug: renren-domain-security
source_filename: renren-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.renren.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: renren.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - renren.com.eo.dnse0.com.\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/renren/security/renren-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
- Consumer
- Social Network
- Social Media
- Web
- China
---
