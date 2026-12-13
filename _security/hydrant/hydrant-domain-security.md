---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: hydrant.com
  spf: true
hosts:
- cert_expires: Jan 16 00:00:07 2027 GMT
  host: hydrant.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hydrant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hydrant, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Hydrant
provider_slug: hydrant
slug: hydrant-domain-security
source_filename: hydrant-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hydrant.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 00:00:07 2027 GMT\n  hsts: false\ndomains:\n- domain: hydrant.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hydrant/security/hydrant-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Fire Safety
- Water Infrastructure
- GIS
- Inspection
---
