---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: monolithcorp.com
  spf: true
hosts:
- host: monolithcorp.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1147)'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Monolithcorp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Monolithcorp, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Monolithcorp
provider_slug: monolithcorp
slug: monolithcorp-domain-security
source_filename: monolithcorp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: monolithcorp.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1147)'\n  hsts: null\ndomains:\n- domain: monolithcorp.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monolithcorp/security/monolithcorp-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Technology
- Advisory
- Risk Management
- Fortune 100
---
