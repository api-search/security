---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: tallcityexploration.com
  spf: true
hosts:
- host: tallcityexploration.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''tallcityexp'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tall City Exploration Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tall City Exploration, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Tall City Exploration
provider_slug: tallcityexploration
slug: tallcityexploration-domain-security
source_filename: tallcityexploration-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tallcityexploration.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''tallcityexp'\n  hsts: null\ndomains:\n- domain: tallcityexploration.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tallcityexploration/security/tallcityexploration-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Urban
- Data
- Exploration
---
