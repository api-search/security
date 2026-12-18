---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: golorry.com
  spf: true
hosts:
- cert_expires: Jan 24 12:32:01 2027 GMT
  host: www.golorry.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GoLorry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoLorry, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: GoLorry
provider_slug: golorry
slug: golorry-domain-security
source_filename: golorry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.golorry.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 12:32:01 2027 GMT\n  hsts: null\ndomains:\n- domain: golorry.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/golorry/security/golorry-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Logistics
- Trucking
- Freight
- Marketplace
- India
---
