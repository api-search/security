---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wwhois.ru
  spf: false
hosts:
- cert_expires: Jan  6 04:16:32 2027 GMT
  host: wwhois.ru
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WWHOIS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WWHOIS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: WWHOIS
provider_slug: wwhois-ru
slug: wwhois-ru-domain-security
source_filename: wwhois-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wwhois.ru\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 04:16:32 2027 GMT\n  hsts: false\ndomains:\n- domain: wwhois.ru\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wwhois-ru/security/wwhois-ru-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- WHOIS
- Domain
- IP Geolocation
- DNS
---
