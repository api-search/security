---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: positionguardai.com
  spf: true
hosts:
- cert_expires: Jan  5 08:24:37 2027 GMT
  host: positionguardai.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PositionGuard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PositionGuard, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PositionGuard
provider_slug: positionguardai-com
slug: positionguardai-com-domain-security
source_filename: positionguardai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: positionguardai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 08:24:37 2027 GMT\n  hsts: false\ndomains:\n- domain: positionguardai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/positionguardai-com/security/positionguardai-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Location Sharing
- Privacy
- Family
- Smart Home
- Assistant
---
