---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sharecontent.io
  spf: false
hosts:
- cert_expires: Feb  9 14:11:21 2027 GMT
  host: sharecontent.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ShareContent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShareContent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: ShareContent
provider_slug: sharecontent-io
slug: sharecontent-io-domain-security
source_filename: sharecontent-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sharecontent.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:11:21 2027 GMT\n  hsts: false\ndomains:\n- domain: sharecontent.io\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sharecontent-io/security/sharecontent-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- URL Shortening
- Link Management
- Analytics
- Marketing
- Software-as-a-Service
---
