---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: saily.com
  spf: true
hosts:
- cert_expires: Feb  7 11:02:20 2027 GMT
  host: saily.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Saily Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Saily, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Saily
provider_slug: saily
slug: saily-domain-security
source_filename: saily-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saily.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 11:02:20 2027 GMT\n  hsts: null\ndomains:\n- domain: saily.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saily/security/saily-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Travel
- eSIM
- Mobile Data
- International
- Telecommunications
---
