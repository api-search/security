---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: cirqll.nl
  spf: true
hosts:
- cert_expires: Jan 18 22:45:39 2027 GMT
  host: cirqll.nl
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cirqll Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cirqll, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Cirqll
provider_slug: cirqll
slug: cirqll-domain-security
source_filename: cirqll-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cirqll.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 22:45:39 2027 GMT\n  hsts: false\ndomains:\n- domain: cirqll.nl\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cirqll/security/cirqll-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- CRM
- Software-as-a-Service
- Netherlands
- Business
- Automation
- Company
---
