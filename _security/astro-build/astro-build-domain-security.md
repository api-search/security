---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: astro.build
  spf: false
hosts:
- cert_expires: Mar  9 20:15:21 2027 GMT
  host: astro.build
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Astro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Astro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Astro
provider_slug: astro-build
slug: astro-build-domain-security
source_filename: astro-build-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: astro.build\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 20:15:21 2027 GMT\n  hsts: false\ndomains:\n- domain: astro.build\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/astro-build/security/astro-build-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Web Framework
- Open Source
- JavaScript
- Static Site Generator
- Developer Tools
- MCP
---
