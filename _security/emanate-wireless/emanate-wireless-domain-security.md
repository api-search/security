---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: emanatewireless.com
  spf: true
hosts:
- cert_expires: Jan 23 18:44:19 2027 GMT
  host: emanatewireless.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Emanate Wireless Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emanate Wireless, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Emanate Wireless
provider_slug: emanate-wireless
slug: emanate-wireless-domain-security
source_filename: emanate-wireless-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emanatewireless.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 18:44:19 2027 GMT\n  hsts: false\ndomains:\n- domain: emanatewireless.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emanate-wireless/security/emanate-wireless-domain-security.yml
summary_line: TLSv1.3
tags:
- RTLS
- BLE
- Clinical Asset Monitoring
- Cold Storage
---
