---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tomevault.io
  spf: true
hosts:
- cert_expires: Jan 29 00:07:30 2027 GMT
  host: tomevault.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TomeVault Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TomeVault, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TomeVault
provider_slug: tomevault-io
slug: tomevault-io-domain-security
source_filename: tomevault-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tomevault.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 00:07:30 2027 GMT\n  hsts: false\ndomains:\n- domain: tomevault.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tomevault-io/security/tomevault-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Compliance
- Auditing
- Platform
- Privacy
---
