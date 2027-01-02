---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: true
  domain: virginvoyages.com
  spf: true
hosts:
- cert_expires: Jun  9 12:40:14 2027 GMT
  host: virginvoyages.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Virgin Voyages Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Virgin Voyages, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Virgin Voyages
provider_slug: virgin-voyages
slug: virgin-voyages-domain-security
source_filename: virgin-voyages-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: virginvoyages.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 12:40:14 2027 GMT\n  hsts: false\ndomains:\n- domain: virginvoyages.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/virgin-voyages/security/virgin-voyages-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Cruises
- Adults‑only
- Travel
- Destination travel
- Onboard amenities
- Group Travel
- Cruise financing
---
