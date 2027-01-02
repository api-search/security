---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: sparcsensor.com
  spf: false
hosts:
- cert_expires: May 15 23:59:59 2027 GMT
  host: sparcsensor.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sparcsensor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sparcsensor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Sparcsensor
provider_slug: sparcsensor
slug: sparcsensor-domain-security
source_filename: sparcsensor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sparcsensor.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: sparcsensor.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sparcsensor/security/sparcsensor-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Sensors
- IoT
- Manufacturing
- Germany
---
