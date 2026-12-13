---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: bostonpharmaceuticals.com
  spf: true
hosts:
- host: bostonpharmaceuticals.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''bostonpharm'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bostonpharmaceuticals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bostonpharmaceuticals, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bostonpharmaceuticals
provider_slug: bostonpharmaceuticals
slug: bostonpharmaceuticals-domain-security
source_filename: bostonpharmaceuticals-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bostonpharmaceuticals.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''bostonpharm'\n  hsts: null\ndomains:\n- domain: bostonpharmaceuticals.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bostonpharmaceuticals/security/bostonpharmaceuticals-domain-security.yml
summary_line: DMARC
tags:
- Company
---
