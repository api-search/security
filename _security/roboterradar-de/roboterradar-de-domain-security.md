---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: roboterradar.de
  spf: true
hosts:
- cert_expires: Jan 29 02:19:46 2027 GMT
  host: roboterradar.de
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Roboterradar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Roboterradar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Roboterradar
provider_slug: roboterradar-de
slug: roboterradar-de-domain-security
source_filename: roboterradar-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roboterradar.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 02:19:46 2027 GMT\n  hsts: false\ndomains:\n- domain: roboterradar.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roboterradar-de/security/roboterradar-de-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Robotics
- Magazine
- Artificial Intelligence
- German
- News
---
