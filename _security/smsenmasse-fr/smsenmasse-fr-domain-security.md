---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: smsenmasse.fr
  spf: true
hosts:
- cert_expires: Jan  7 20:48:58 2027 GMT
  host: smsenmasse.fr
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SMS en Masse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SMS en Masse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SMS en Masse
provider_slug: smsenmasse-fr
slug: smsenmasse-fr-domain-security
source_filename: smsenmasse-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smsenmasse.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 20:48:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: smsenmasse.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smsenmasse-fr/security/smsenmasse-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- SMS
- Marketing
- Communications
- Bulk Messaging
- France
---
