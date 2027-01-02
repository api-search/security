---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: taimeitech.com
  spf: true
hosts:
- host: taimeitech.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''taimeitech.'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Taimei Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taimei Technology, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Taimei Technology
provider_slug: taimei-technology
slug: taimei-technology-domain-security
source_filename: taimei-technology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taimeitech.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''taimeitech.'\n  hsts: null\ndomains:\n- domain: taimeitech.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taimei-technology/security/taimei-technology-domain-security.yml
summary_line: DMARC
tags:
- Company
---
