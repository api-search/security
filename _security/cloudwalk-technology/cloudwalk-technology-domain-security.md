---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: cloudwalk.com
  spf: true
hosts:
- host: cloudwalk.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cloudwalk Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloudwalk Technology, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Cloudwalk Technology
provider_slug: cloudwalk-technology
slug: cloudwalk-technology-domain-security
source_filename: cloudwalk-technology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cloudwalk.com\n  https: false\ndomains:\n- domain: cloudwalk.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudwalk-technology/security/cloudwalk-technology-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
