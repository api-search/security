---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: supermailbox.app
  spf: true
hosts:
- cert_expires: Jan  7 14:27:58 2027 GMT
  host: supermailbox.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SuperMailbox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SuperMailbox, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SuperMailbox
provider_slug: supermailbox-app
slug: supermailbox-app-domain-security
source_filename: supermailbox-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supermailbox.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 14:27:58 2027 GMT\n  hsts: false\ndomains:\n- domain: supermailbox.app\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supermailbox-app/security/supermailbox-app-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Email
- Artificial Intelligence
- Productivity
- Software-as-a-Service
- Unified Inbox
---
