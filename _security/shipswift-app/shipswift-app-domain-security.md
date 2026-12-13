---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: shipswift.app
  spf: true
hosts:
- cert_expires: Jan  5 15:10:01 2027 GMT
  host: shipswift.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ShipSwift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShipSwift, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ShipSwift
provider_slug: shipswift-app
slug: shipswift-app-domain-security
source_filename: shipswift-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shipswift.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 15:10:01 2027 GMT\n  hsts: false\ndomains:\n- domain: shipswift.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shipswift-app/security/shipswift-app-domain-security.yml
summary_line: TLSv1.3
tags:
- SwiftUI
- iOS
- Artificial Intelligence
- Skills
- Backend
---
