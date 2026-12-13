---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: watchtower.lat
  spf: false
hosts:
- cert_expires: Dec 29 01:18:17 2026 GMT
  host: watchtower.lat
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Watchtower Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Watchtower, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Watchtower
provider_slug: watchtower-lat
slug: watchtower-lat-domain-security
source_filename: watchtower-lat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: watchtower.lat\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 01:18:17 2026 GMT\n  hsts: false\ndomains:\n- domain: watchtower.lat\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/watchtower-lat/security/watchtower-lat-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Job Monitoring
- Artificial Intelligence
- Tech Jobs
---
