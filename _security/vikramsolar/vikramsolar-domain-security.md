---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: vikramsolar.com
  spf: true
hosts:
- host: vikramsolar.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''vikramsolar'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vikramsolar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vikramsolar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vikramsolar
provider_slug: vikramsolar
slug: vikramsolar-domain-security
source_filename: vikramsolar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vikramsolar.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''vikramsolar'\n  hsts: null\ndomains:\n- domain: vikramsolar.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vikramsolar/security/vikramsolar-domain-security.yml
summary_line: DMARC
tags:
- Company
---
