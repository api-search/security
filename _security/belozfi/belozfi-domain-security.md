---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: belozfi.com.mx
  spf: false
hosts:
- cert_expires: May  5 09:20:26 2027 GMT
  host: www.belozfi.com.mx
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BelozFi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BelozFi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: BelozFi
provider_slug: belozfi
slug: belozfi-domain-security
source_filename: belozfi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.belozfi.com.mx\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 09:20:26 2027 GMT\n  hsts: false\ndomains:\n- domain: belozfi.com.mx\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/belozfi/security/belozfi-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
