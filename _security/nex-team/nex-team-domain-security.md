---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: nexteam.io
  spf: true
hosts:
- cert_expires: Jan 19 17:46:42 2027 GMT
  host: www.nexteam.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nexteam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nexteam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nexteam
provider_slug: nex-team
slug: nex-team-domain-security
source_filename: nex-team-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nexteam.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 17:46:42 2027 GMT\n  hsts: false\ndomains:\n- domain: nexteam.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nex-team/security/nex-team-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance Talent
- Remote Accounting
- FP&A
- Investment Banking
- Private Equity
- Data Analytics
- Digital Marketing
---
