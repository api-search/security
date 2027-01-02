---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: helpathome.com
  spf: true
hosts:
- cert_expires: Jan 27 01:05:45 2027 GMT
  host: helpathome.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Help at Home Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Help at Home, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Help at Home
provider_slug: helpathome
slug: helpathome-domain-security
source_filename: helpathome-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: helpathome.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 01:05:45 2027 GMT\n  hsts: null\ndomains:\n- domain: helpathome.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/helpathome/security/helpathome-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Home Care
- Senior Care
- Medicaid
- Veteran Services
---
