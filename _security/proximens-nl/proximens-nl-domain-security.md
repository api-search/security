---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: true
  domain: proximens.nl
  spf: true
hosts:
- cert_expires: Feb  6 16:56:35 2027 GMT
  host: proximens.nl
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Proximens Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Proximens, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Proximens
provider_slug: proximens-nl
slug: proximens-nl-domain-security
source_filename: proximens-nl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proximens.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 16:56:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: proximens.nl\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proximens-nl/security/proximens-nl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Automation
- Dashboards
- Dutch
- Growth Partner
---
