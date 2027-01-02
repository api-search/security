---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: nexusbe.com
  spf: true
hosts:
- cert_expires: May 10 10:01:10 2027 GMT
  host: nexusbe.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NexusBe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NexusBe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: NexusBe
provider_slug: nexusbe
slug: nexusbe-domain-security
source_filename: nexusbe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nexusbe.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 10:01:10 2027 GMT\n  hsts: false\ndomains:\n- domain: nexusbe.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nexusbe/security/nexusbe-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Semiconductors
- Equipment
- ALD
- Venture
---
