---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: apolink.space
  spf: true
hosts:
- cert_expires: Feb 18 02:43:29 2027 GMT
  host: apolink.space
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apolink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apolink, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Apolink
provider_slug: apolink
slug: apolink-domain-security
source_filename: apolink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apolink.space\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 02:43:29 2027 GMT\n  hsts: false\ndomains:\n- domain: apolink.space\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apolink/security/apolink-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Satellite
- Space
- Satellite Communications
- Data-Relay
- Low Earth Orbit
- Telecommunications
---
