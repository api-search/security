---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: kaazing.com
  spf: true
hosts:
- cert_expires: Jan  2 02:05:37 2027 GMT
  host: kaazing.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kaazing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kaazing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kaazing
provider_slug: kaazing
slug: kaazing-domain-security
source_filename: kaazing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kaazing.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 02:05:37 2027 GMT\n  hsts: false\ndomains:\n- domain: kaazing.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kaazing/security/kaazing-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Real-Time
- Streaming
- Messaging
- WebSocket
---
