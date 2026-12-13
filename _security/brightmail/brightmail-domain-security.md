---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: brightmail.com
  spf: false
hosts:
- host: www.brightmail.com
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''www.brightm'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Brightmail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brightmail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Brightmail
provider_slug: brightmail
slug: brightmail-domain-security
source_filename: brightmail-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brightmail.com\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''www.brightm'\n  hsts: null\ndomains:\n- domain: brightmail.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brightmail/security/brightmail-domain-security.yml
summary_line: DMARC
tags:
- Company
- Email
- Anti-Spam
- Email Security
- Security
- Messaging
- Defunct
- Acquired
---
