---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: skillforge99.com
  spf: true
hosts:
- cert_expires: Jan  7 02:59:15 2027 GMT
  host: skillforge99.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: skillforge99-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for skillforge99-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: skillforge99-com
provider_slug: skillforge99-com
slug: skillforge99-com-domain-security
source_filename: skillforge99-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skillforge99.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 02:59:15 2027 GMT\n  hsts: false\ndomains:\n- domain: skillforge99.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skillforge99-com/security/skillforge99-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
