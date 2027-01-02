---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: megarobo.com
  spf: true
hosts:
- cert_expires: Jan 20 06:07:55 2027 GMT
  host: megarobo.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Megarobo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Megarobo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Megarobo
provider_slug: megarobo
slug: megarobo-domain-security
source_filename: megarobo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: megarobo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 06:07:55 2027 GMT\n  hsts: null\ndomains:\n- domain: megarobo.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/megarobo/security/megarobo-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
