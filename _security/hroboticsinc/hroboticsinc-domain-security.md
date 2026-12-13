---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: hroboticsinc.com
  spf: true
hosts:
- cert_expires: May 26 23:59:59 2027 GMT
  host: en.hroboticsinc.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: H Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for H Robotics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: H Robotics
provider_slug: hroboticsinc
slug: hroboticsinc-domain-security
source_filename: hroboticsinc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: en.hroboticsinc.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: hroboticsinc.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hroboticsinc/security/hroboticsinc-domain-security.yml
summary_line: TLSv1.3
tags:
- Robotics
- Healthcare
- Medical Devices
- Rehabilitation
- South Korea
---
