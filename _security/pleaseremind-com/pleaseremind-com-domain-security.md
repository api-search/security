---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pleaseremind.com
  spf: false
hosts:
- cert_expires: Jan 20 08:28:34 2027 GMT
  host: pleaseremind.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Please Remind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Please Remind, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Please Remind
provider_slug: pleaseremind-com
slug: pleaseremind-com-domain-security
source_filename: pleaseremind-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pleaseremind.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 08:28:34 2027 GMT\n  hsts: false\ndomains:\n- domain: pleaseremind.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pleaseremind-com/security/pleaseremind-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Reminder
- Productivity
- Notification
- Software-as-a-Service
- Services
---
