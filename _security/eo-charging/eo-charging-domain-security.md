---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: eocharging.com
  spf: true
hosts:
- cert_expires: May 16 23:59:59 2027 GMT
  host: www.eocharging.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EO Charging Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EO Charging, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: EO Charging
provider_slug: eo-charging
slug: eo-charging-domain-security
source_filename: eo-charging-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eocharging.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: eocharging.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eo-charging/security/eo-charging-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- EV Charging
- Fleet Electrification
- Energy Management
- Hardware
- Software
- Construction
- Support
---
