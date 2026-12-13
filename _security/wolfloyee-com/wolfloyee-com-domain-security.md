---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wolfloyee.com
  spf: true
hosts:
- host: wolfloyee.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''wolfloyee.c'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: wolfloyee-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for wolfloyee-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: wolfloyee-com
provider_slug: wolfloyee-com
slug: wolfloyee-com-domain-security
source_filename: wolfloyee-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wolfloyee.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''wolfloyee.c'\n  hsts: null\ndomains:\n- domain: wolfloyee.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wolfloyee-com/security/wolfloyee-com-domain-security.yml
summary_line: DMARC
tags:
- Company
---
