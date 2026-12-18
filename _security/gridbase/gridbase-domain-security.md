---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: gridbase.ai
  spf: true
hosts:
- cert_expires: May  5 23:59:59 2027 GMT
  host: www.gridbase.ai
  hsts: true
  hsts_max_age: 10886400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gridbase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gridbase, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gridbase
provider_slug: gridbase
slug: gridbase-domain-security
source_filename: gridbase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gridbase.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\ndomains:\n- domain: gridbase.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gridbase/security/gridbase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Facilities Management
- CMMS
- Building Intelligence
- Geospatial
- Asset Management
- Work Orders
- Preventive Maintenance
- Government
- Education
---
