---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: hyperfair.com
  spf: true
hosts:
- cert_expires: Mar 18 08:13:39 2027 GMT
  host: hyperfair.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hyperfair Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hyperfair, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Hyperfair
provider_slug: hyperfair
slug: hyperfair-domain-security
source_filename: hyperfair-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hyperfair.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 08:13:39 2027 GMT\n  hsts: false\ndomains:\n- domain: hyperfair.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hyperfair/security/hyperfair-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Platform
- Digital Twin
- Extended Reality
- Immersive
---
