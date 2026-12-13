---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: staylist.world
  spf: true
hosts:
- cert_expires: Feb 20 07:24:52 2027 GMT
  host: staylist.world
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: staylist-world Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for staylist-world, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: staylist-world
provider_slug: staylist-world
slug: staylist-world-domain-security
source_filename: staylist-world-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: staylist.world\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 07:24:52 2027 GMT\n  hsts: null\ndomains:\n- domain: staylist.world\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/staylist-world/security/staylist-world-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
