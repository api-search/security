---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: commando.dev
  spf: true
hosts:
- cert_expires: Feb 15 04:19:49 2027 GMT
  host: commando.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CommandK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CommandK, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: CommandK
provider_slug: commandk
slug: commandk-domain-security
source_filename: commandk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: commando.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:19:49 2027 GMT\n  hsts: false\ndomains:\n- domain: commando.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/commandk/security/commandk-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
