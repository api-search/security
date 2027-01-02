---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: joinrelay.app
  spf: true
hosts:
- cert_expires: Feb  1 04:38:35 2027 GMT
  host: www.joinrelay.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Relay Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Relay Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Relay Health
provider_slug: relay-health
slug: relay-health-domain-security
source_filename: relay-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.joinrelay.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 04:38:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: joinrelay.app\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relay-health/security/relay-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Digital Health
- Mental Health
- Addiction Recovery
- Peer Support
- Behavioral Health
- Consumer App
---
