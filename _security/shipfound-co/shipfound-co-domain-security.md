---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: shipfound.co
  spf: true
hosts:
- cert_expires: Jan 13 10:59:02 2027 GMT
  host: shipfound.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shipfound Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shipfound, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Shipfound
provider_slug: shipfound-co
slug: shipfound-co-domain-security
source_filename: shipfound-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shipfound.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 10:59:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shipfound.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shipfound-co/security/shipfound-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software-as-a-Service
- Growth
- Artificial Intelligence
- Automation
- Marketing
---
