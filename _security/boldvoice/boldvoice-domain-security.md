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
  domain: boldvoice.com
  spf: true
hosts:
- cert_expires: Mar  8 05:25:44 2027 GMT
  host: boldvoice.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BoldVoice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BoldVoice, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BoldVoice
provider_slug: boldvoice
slug: boldvoice-domain-security
source_filename: boldvoice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boldvoice.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 05:25:44 2027 GMT\n  hsts: false\ndomains:\n- domain: boldvoice.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boldvoice/security/boldvoice-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
