---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: skinow.co
  spf: true
hosts:
- cert_expires: Feb 14 17:43:12 2027 GMT
  host: skinow.co
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: skinow-co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for skinow-co, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: skinow-co
provider_slug: skinow-co
slug: skinow-co-domain-security
source_filename: skinow-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skinow.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 17:43:12 2027 GMT\n  hsts: false\ndomains:\n- domain: skinow.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skinow-co/security/skinow-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
