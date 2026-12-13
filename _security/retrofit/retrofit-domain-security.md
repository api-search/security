---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: lysine.dev
  spf: false
hosts:
- cert_expires: Feb 13 15:54:19 2027 GMT
  host: lysine.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Retrofit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Retrofit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Retrofit
provider_slug: retrofit
slug: retrofit-domain-security
source_filename: retrofit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lysine.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:54:19 2027 GMT\n  hsts: false\ndomains:\n- domain: lysine.dev\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/retrofit/security/retrofit-domain-security.yml
summary_line: TLSv1.3
tags:
- Android
- HTTP Client
- Java
- Kotlin
- Library
- Mobile
- Open Source
- SDK
- Square
---
