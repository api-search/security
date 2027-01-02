---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: crescendo.health
  spf: true
hosts:
- cert_expires: Feb 11 13:35:10 2027 GMT
  host: www.crescendo.health
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Crescendo Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crescendo Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Crescendo Health
provider_slug: crescendo-health
slug: crescendo-health-domain-security
source_filename: crescendo-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.crescendo.health\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:35:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: crescendo.health\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crescendo-health/security/crescendo-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Health Tech
- Clinical Research
- Privacy
- Patient Engagement
---
