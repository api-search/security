---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: cas-space.com
  spf: false
hosts:
- host: cas-space.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''cas-space.c'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 中科宇航 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 中科宇航, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: 中科宇航
provider_slug: cas-space
slug: cas-space-domain-security
source_filename: cas-space-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cas-space.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''cas-space.c'\n  hsts: null\ndomains:\n- domain: cas-space.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cas-space/security/cas-space-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
