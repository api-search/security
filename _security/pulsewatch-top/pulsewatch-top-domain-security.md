---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: pulsewatch.top
  spf: false
hosts:
- cert_expires: Dec 28 12:02:05 2026 GMT
  host: pulsewatch.top
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PulseWatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PulseWatch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: PulseWatch
provider_slug: pulsewatch-top
slug: pulsewatch-top-domain-security
source_filename: pulsewatch-top-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pulsewatch.top\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 12:02:05 2026 GMT\n  hsts: false\ndomains:\n- domain: pulsewatch.top\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pulsewatch-top/security/pulsewatch-top-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Monitoring
- Competitive Intelligence
- Pricing
- Software-as-a-Service
---
