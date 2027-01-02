---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: rich-sys.com
  spf: true
hosts:
- host: rich-sys.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wuxi Rich Intelligent Equipment Co., Ltd. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wuxi Rich Intelligent Equipment Co., Ltd., probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wuxi Rich Intelligent Equipment Co., Ltd.
provider_slug: rich-sys
slug: rich-sys-domain-security
source_filename: rich-sys-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rich-sys.com\n  https: false\ndomains:\n- domain: rich-sys.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rich-sys/security/rich-sys-domain-security.yml
summary_line: DMARC
tags:
- Company
---
