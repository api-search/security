---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: wise.live
  spf: false
hosts:
- cert_expires: May  2 23:59:59 2027 GMT
  host: www.wise.live
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WiseLive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WiseLive, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: WiseLive
provider_slug: wise-live
slug: wise-live-domain-security
source_filename: wise-live-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wise.live\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: wise.live\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wise-live/security/wise-live-domain-security.yml
summary_line: TLSv1.3
tags:
- Education
- Software-as-a-Service
- Tutoring
- Scheduling
- Artificial Intelligence
---
