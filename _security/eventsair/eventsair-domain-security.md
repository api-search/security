---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: eventsair.com
  spf: true
hosts:
- cert_expires: Jan 28 08:03:55 2027 GMT
  host: www.eventsair.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EventsAir Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EventsAir, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EventsAir
provider_slug: eventsair
slug: eventsair-domain-security
source_filename: eventsair-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eventsair.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 08:03:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: eventsair.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eventsair/security/eventsair-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Event
- Event Management
- Event Registration
- Virtual Events
- Hybrid Events
- GraphQL
---
