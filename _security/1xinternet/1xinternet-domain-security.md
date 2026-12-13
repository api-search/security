---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: 1xinternet.com
  spf: true
hosts:
- cert_expires: Dec  9 03:29:38 2026 GMT
  host: 1xinternet.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 1xINTERNET Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 1xINTERNET, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 1xINTERNET
provider_slug: 1xinternet
slug: 1xinternet-domain-security
source_filename: 1xinternet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 1xinternet.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec  9 03:29:38 2026 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: 1xinternet.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/1xinternet/security/1xinternet-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Digital Agency
- Drupal
- Content Management
- Artificial Intelligence
- Web Development
---
