---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scottishpacific.com
  spf: true
hosts:
- host: www.scottishpacific.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scottish Pacific Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scottish Pacific, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Scottish Pacific
provider_slug: scottishpacific
slug: scottishpacific-domain-security
source_filename: scottishpacific-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.scottishpacific.com\n  https: false\ndomains:\n- domain: scottishpacific.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scottishpacific/security/scottishpacific-domain-security.yml
summary_line: DMARC
tags:
- Company
---
