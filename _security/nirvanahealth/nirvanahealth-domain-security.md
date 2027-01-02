---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: nirvanahealth.ai
  spf: false
hosts:
- host: www.nirvanahealth.ai
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1147)'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nirvana Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nirvana Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Nirvana Health
provider_slug: nirvanahealth
slug: nirvanahealth-domain-security
source_filename: nirvanahealth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nirvanahealth.ai\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1147)'\n  hsts: null\ndomains:\n- domain: nirvanahealth.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nirvanahealth/security/nirvanahealth-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Healthcare
- Automation
- Claims Processing
- Patient Portal
- RPA
---
