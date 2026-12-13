---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: tedscout.eu
  spf: true
hosts:
- cert_expires: Dec 30 02:09:02 2026 GMT
  host: tedscout.eu
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: tedscout-eu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tedscout-eu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: tedscout-eu
provider_slug: tedscout-eu
slug: tedscout-eu-domain-security
source_filename: tedscout-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tedscout.eu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 02:09:02 2026 GMT\n  hsts: null\ndomains:\n- domain: tedscout.eu\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tedscout-eu/security/tedscout-eu-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
