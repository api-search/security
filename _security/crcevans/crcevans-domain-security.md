---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: crcevans.com
  spf: true
hosts:
- cert_expires: Feb 12 00:27:40 2027 GMT
  host: crcevans.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CRC Evans Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CRC Evans, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: CRC Evans
provider_slug: crcevans
slug: crcevans-domain-security
source_filename: crcevans-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crcevans.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 00:27:40 2027 GMT\n  hsts: false\ndomains:\n- domain: crcevans.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crcevans/security/crcevans-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Welding
- Coating
- Pipelines
- Energy
- Infrastructure
- Industrial Equipment
---
