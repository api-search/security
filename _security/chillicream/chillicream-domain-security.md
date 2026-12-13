---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: chillicream.com
  spf: true
hosts:
- cert_expires: Jan 26 16:49:09 2027 GMT
  host: chillicream.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ChilliCream Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChilliCream, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ChilliCream
provider_slug: chillicream
slug: chillicream-domain-security
source_filename: chillicream-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chillicream.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 16:49:09 2027 GMT\n  hsts: false\ndomains:\n- domain: chillicream.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chillicream/security/chillicream-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- GraphQL
- .NET
- API Federation
- Developer Tools
- Observability
- Open Source
---
