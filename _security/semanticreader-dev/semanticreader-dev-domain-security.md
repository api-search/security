---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: semanticreader.dev
  spf: true
hosts:
- cert_expires: Feb  9 12:03:47 2027 GMT
  host: semanticreader.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Semantic Reader Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Semantic Reader, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Semantic Reader
provider_slug: semanticreader-dev
slug: semanticreader-dev-domain-security
source_filename: semanticreader-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: semanticreader.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:03:47 2027 GMT\n  hsts: false\ndomains:\n- domain: semanticreader.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/semanticreader-dev/security/semanticreader-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Compilers
- Code
- TypeScript
- JavaScript
- Developer Tools
---
