---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: teamo360.com
  spf: true
hosts:
- cert_expires: Jan 17 17:09:15 2027 GMT
  host: teamo360.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Teamo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teamo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Teamo
provider_slug: teamo360-com
slug: teamo360-com-domain-security
source_filename: teamo360-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teamo360.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:09:15 2027 GMT\n  hsts: false\ndomains:\n- domain: teamo360.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teamo360-com/security/teamo360-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Time Tracking
- Agency Software
---
