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
  domain: relocation123.com
  spf: true
hosts:
- cert_expires: Jan  8 03:55:39 2027 GMT
  host: relocation123.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Relocation123 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Relocation123, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Relocation123
provider_slug: relocation123-com
slug: relocation123-com-domain-security
source_filename: relocation123-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: relocation123.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 03:55:39 2027 GMT\n  hsts: false\ndomains:\n- domain: relocation123.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relocation123-com/security/relocation123-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Relocation
- Moving Abroad
- Customs
- Immigration
- Guides
---
