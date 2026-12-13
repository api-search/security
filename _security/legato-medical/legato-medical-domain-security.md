---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: legatomedical.com
  spf: true
hosts:
- host: legatomedical.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''legatomedic'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Legato Medical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Legato Medical, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Legato Medical
provider_slug: legato-medical
slug: legato-medical-domain-security
source_filename: legato-medical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: legatomedical.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''legatomedic'\n  hsts: null\ndomains:\n- domain: legatomedical.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/legato-medical/security/legato-medical-domain-security.yml
summary_line: DMARC
tags:
- Healthcare
- Medical
- GERD
- Disease Management
- Patient Care
---
