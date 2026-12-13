---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: showoff.dev
  spf: true
hosts:
- cert_expires: Dec 26 14:30:37 2026 GMT
  host: showoff.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Showoff.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Showoff.dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Showoff.dev
provider_slug: showoff-dev
slug: showoff-dev-domain-security
source_filename: showoff-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: showoff.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 14:30:37 2026 GMT\n  hsts: false\ndomains:\n- domain: showoff.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/showoff-dev/security/showoff-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- 3D mockup
- App Store images
- Launch Videos
- Browser editor
---
