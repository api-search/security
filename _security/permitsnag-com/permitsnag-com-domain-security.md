---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: permitsnag.com
  spf: false
hosts:
- cert_expires: Dec 19 15:54:26 2026 GMT
  host: permitsnag.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PermitSnag Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PermitSnag, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: PermitSnag
provider_slug: permitsnag-com
slug: permitsnag-com-domain-security
source_filename: permitsnag-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: permitsnag.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 19 15:54:26 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: permitsnag.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/permitsnag-com/security/permitsnag-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Outdoors
- Permits
- Alerts
- Camping
- Travel
---
