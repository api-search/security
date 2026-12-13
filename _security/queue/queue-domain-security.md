---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: queue.com
  spf: false
hosts:
- cert_expires: Jan 16 21:54:23 2027 GMT
  host: www.queue.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Queue Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Queue, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Queue
provider_slug: queue
slug: queue-domain-security
source_filename: queue-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.queue.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 21:54:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: queue.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/queue/security/queue-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
