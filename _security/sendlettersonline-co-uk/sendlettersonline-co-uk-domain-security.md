---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: sendlettersonline.co.uk
  spf: true
hosts:
- cert_expires: Jan 11 00:52:59 2027 GMT
  host: sendlettersonline.co.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Send Letters Online Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Send Letters Online, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Send Letters Online
provider_slug: sendlettersonline-co-uk
slug: sendlettersonline-co-uk-domain-security
source_filename: sendlettersonline-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendlettersonline.co.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 00:52:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sendlettersonline.co.uk\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendlettersonline-co-uk/security/sendlettersonline-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Letters
- Postal
- United Kingdom
---
