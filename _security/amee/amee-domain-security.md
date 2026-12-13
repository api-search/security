---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: amee.com
  spf: true
hosts:
- host: amee.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''amee.com''. '
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AMEE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AMEE, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AMEE
provider_slug: amee
slug: amee-domain-security
source_filename: amee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: amee.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''amee.com''. '\n  hsts: null\ndomains:\n- domain: amee.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amee/security/amee-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Carbon
- Emissions
- Energy Data
- Sustainability
- Open Data
- Environmental Intelligence
- Defunct
---
