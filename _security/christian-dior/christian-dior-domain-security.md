---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: dior.com
  spf: true
hosts:
- cert_expires: Jan 15 11:13:46 2027 GMT
  host: dior.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Christian Dior (LVMH) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Christian Dior (LVMH), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Christian Dior (LVMH)
provider_slug: christian-dior
slug: christian-dior-domain-security
source_filename: christian-dior-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dior.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 11:13:46 2027 GMT\n  hsts: null\ndomains:\n- domain: dior.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/christian-dior/security/christian-dior-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
