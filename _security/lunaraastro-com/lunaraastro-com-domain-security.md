---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dnssec: false
  domain: lunaraastro.com
  spf: true
hosts:
- cert_expires: Jan 13 09:05:04 2027 GMT
  host: lunaraastro.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lunara Astro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lunara Astro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lunara Astro
provider_slug: lunaraastro-com
slug: lunaraastro-com-domain-security
source_filename: lunaraastro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lunaraastro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 09:05:04 2027 GMT\n  hsts: false\ndomains:\n- domain: lunaraastro.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n"
source_yaml_url: https://artifacts.apis.io/lunaraastro-com/security/lunaraastro-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Astrology
- Birth Chart
- Compatibility
---
