---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: ticketglide.com
  spf: true
hosts:
- cert_expires: Apr 20 06:27:11 2027 GMT
  host: ticketglide.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TicketGlide Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TicketGlide, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TicketGlide
provider_slug: ticketglide-com
slug: ticketglide-com-domain-security
source_filename: ticketglide-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ticketglide.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 06:27:11 2027 GMT\n  hsts: false\ndomains:\n- domain: ticketglide.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ticketglide-com/security/ticketglide-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Travel
- Ticketing
- Tours
- Activities
- Booking
---
