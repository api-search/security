---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: trendsconnector.com
  spf: true
hosts:
- host: trendsconnector.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: trendsconnector-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for trendsconnector-com, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: trendsconnector-com
provider_slug: trendsconnector-com
slug: trendsconnector-com-domain-security
source_filename: trendsconnector-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trendsconnector.com\n  https: false\ndomains:\n- domain: trendsconnector.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trendsconnector-com/security/trendsconnector-com-domain-security.yml
summary_line: DMARC
tags:
- Company
---
