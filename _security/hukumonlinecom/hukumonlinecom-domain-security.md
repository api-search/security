---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: true
  domain: hukumonline.com
  spf: true
hosts:
- cert_expires: Feb  6 14:00:32 2027 GMT
  host: www.hukumonline.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hukumonline Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hukumonline, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Hukumonline
provider_slug: hukumonlinecom
slug: hukumonlinecom-domain-security
source_filename: hukumonlinecom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hukumonline.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 14:00:32 2027 GMT\n  hsts: null\ndomains:\n- domain: hukumonline.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hukumonlinecom/security/hukumonlinecom-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Legal Tech
- Indonesia
- Platform
- Compliance
- Services
---
