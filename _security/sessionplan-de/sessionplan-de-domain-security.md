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
  domain: sessionplan.de
  spf: true
hosts:
- cert_expires: Jan 20 16:35:48 2027 GMT
  host: sessionplan.de
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sessionplan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sessionplan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sessionplan
provider_slug: sessionplan-de
slug: sessionplan-de-domain-security
source_filename: sessionplan-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sessionplan.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 16:35:48 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: sessionplan.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sessionplan-de/security/sessionplan-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Workshop Planning
- Drag And Drop
- Open Source
- Training Tools
---
