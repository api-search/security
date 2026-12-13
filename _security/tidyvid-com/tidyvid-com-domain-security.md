---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tidyvid.com
  spf: true
hosts:
- cert_expires: Jan 26 05:14:43 2027 GMT
  host: tidyvid.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TidyVid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TidyVid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TidyVid
provider_slug: tidyvid-com
slug: tidyvid-com-domain-security
source_filename: tidyvid-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tidyvid.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:14:43 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: tidyvid.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tidyvid-com/security/tidyvid-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Audio
- Video
- Noise Reduction
- Software-as-a-Service
- Media Processing
---
