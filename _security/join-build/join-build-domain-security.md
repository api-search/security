---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: join.build
  spf: true
hosts:
- cert_expires: Jan 26 17:57:53 2027 GMT
  host: join.build
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Join Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Join, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Join
provider_slug: join-build
slug: join-build-domain-security
source_filename: join-build-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: join.build\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 17:57:53 2027 GMT\n  hsts: false\ndomains:\n- domain: join.build\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/join-build/security/join-build-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Preconstruction Software
- Design Management
- Cost Analysis
- Stakeholder Engagement
- Project Visibility
---
