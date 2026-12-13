---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: withrobin.dev
  spf: true
hosts:
- cert_expires: Jan  7 21:01:05 2027 GMT
  host: withrobin.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Robin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Robin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Robin
provider_slug: withrobin-dev
slug: withrobin-dev-domain-security
source_filename: withrobin-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: withrobin.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 21:01:05 2027 GMT\n  hsts: false\ndomains:\n- domain: withrobin.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/withrobin-dev/security/withrobin-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email
- Artificial Intelligence
- Productivity
- Software-as-a-Service
- Communications
---
