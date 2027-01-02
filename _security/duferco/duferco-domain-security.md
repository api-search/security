---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: duferco.com
  spf: true
hosts:
- cert_expires: Jan 13 06:50:05 2027 GMT
  host: duferco.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Duferco Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Duferco, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Duferco
provider_slug: duferco
slug: duferco-domain-security
source_filename: duferco-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: duferco.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 06:50:05 2027 GMT\n  hsts: false\ndomains:\n- domain: duferco.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/duferco/security/duferco-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy Trading
- Steel Production
- Industrial Innovation
- Global Business
---
