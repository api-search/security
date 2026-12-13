---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: arpuplus.com
  spf: true
hosts:
- cert_expires: Jan 10 01:16:43 2027 GMT
  host: www.arpuplus.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ARPU Plus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ARPU Plus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ARPU Plus
provider_slug: arpu-plus
slug: arpu-plus-domain-security
source_filename: arpu-plus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.arpuplus.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 01:16:43 2027 GMT\n  hsts: false\ndomains:\n- domain: arpuplus.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arpu-plus/security/arpu-plus-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
