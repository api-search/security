---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vitena.care
  spf: true
hosts:
- cert_expires: Jun  8 04:13:35 2027 GMT
  host: vitena.care
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vitena Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vitena, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vitena
provider_slug: vitena-care
slug: vitena-care-domain-security
source_filename: vitena-care-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vitena.care\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 04:13:35 2027 GMT\n  hsts: false\ndomains:\n- domain: vitena.care\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vitena-care/security/vitena-care-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Health
- Booking
- Platform
- Wellness
---
