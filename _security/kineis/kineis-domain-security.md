---
api_specs:
- filename: kineis-openapi.json
  format: json
  label: Kineis API
  slug: kineis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kineis/openapi/kineis-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: kineis.com
  spf: true
hosts:
- cert_expires: Jan 23 09:06:59 2027 GMT
  host: kineis.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kineis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kineis, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kineis
provider_slug: kineis
slug: kineis-domain-security
source_filename: kineis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kineis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:06:59 2027 GMT\n  hsts: false\ndomains:\n- domain: kineis.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kineis/security/kineis-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Satellite
- IoT
- Connectivity
- Space
---
