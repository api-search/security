---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: provenpin.com
  spf: true
hosts:
- cert_expires: Jan 13 10:21:20 2027 GMT
  host: provenpin.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ProvenPin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProvenPin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ProvenPin
provider_slug: provenpin-com
slug: provenpin-com-domain-security
source_filename: provenpin-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: provenpin.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 10:21:20 2027 GMT\n  hsts: false\ndomains:\n- domain: provenpin.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/provenpin-com/security/provenpin-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Technology
- Placeholder
- Pause
- Company
---
