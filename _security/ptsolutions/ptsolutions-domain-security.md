---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: ptsolutions.com
  spf: true
hosts:
- cert_expires: Feb 19 14:32:48 2027 GMT
  host: ptsolutions.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PT Solutions Physical Therapy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PT Solutions Physical Therapy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PT Solutions Physical Therapy
provider_slug: ptsolutions
slug: ptsolutions-domain-security
source_filename: ptsolutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ptsolutions.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:32:48 2027 GMT\n  hsts: false\ndomains:\n- domain: ptsolutions.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ptsolutions/security/ptsolutions-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Physical Therapy
- Healthcare
- Rehabilitation
- Orthopedic
- Neurological
---
