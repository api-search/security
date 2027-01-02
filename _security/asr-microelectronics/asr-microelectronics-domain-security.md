---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: asrmicro.com
  spf: true
hosts:
- host: asrmicro.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1130)'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ASR Microelectronics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ASR Microelectronics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ASR Microelectronics
provider_slug: asr-microelectronics
slug: asr-microelectronics-domain-security
source_filename: asr-microelectronics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: asrmicro.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: asrmicro.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/asr-microelectronics/security/asr-microelectronics-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Semiconductors
- Chips
- Wireless Communications
- Cellular
- IoT
- SOC
- Semiconductor IP
- China
---
