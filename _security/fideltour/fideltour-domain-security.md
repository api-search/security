---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: fideltour.com
  spf: true
hosts:
- cert_expires: Feb 22 06:25:05 2027 GMT
  host: www.fideltour.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fideltour Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fideltour, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fideltour
provider_slug: fideltour
slug: fideltour-domain-security
source_filename: fideltour-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fideltour.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 06:25:05 2027 GMT\n  hsts: false\ndomains:\n- domain: fideltour.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fideltour/security/fideltour-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Hospitality
- Software-as-a-Service
- Customer Data Platform
- Artificial Intelligence
---
