---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: momo.global
  spf: true
hosts:
- host: momo.global
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''momo.global'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Momo Global Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Momo Global, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Momo Global
provider_slug: momo-global
slug: momo-global-domain-security
source_filename: momo-global-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: momo.global\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''momo.global'\n  hsts: null\ndomains:\n- domain: momo.global\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/momo-global/security/momo-global-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Mobile Money
- Payments
- Financial Inclusion
- Emerging Markets
- Fintech
---
