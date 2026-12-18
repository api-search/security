---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: daedalus.de
  spf: true
hosts:
- host: daedalus.de
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''daedalus.de'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Daedalus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Daedalus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Daedalus
provider_slug: daedalus
slug: daedalus-domain-security
source_filename: daedalus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: daedalus.de\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''daedalus.de'\n  hsts: null\ndomains:\n- domain: daedalus.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/daedalus/security/daedalus-domain-security.yml
summary_line: DMARC
tags:
- Company
- Manufacturing
- Precision Manufacturing
- Robotics
- Artificial Intelligence
- CNC Machining
- Industrial Automation
- Germany
---
