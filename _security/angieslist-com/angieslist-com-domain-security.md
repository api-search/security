---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: angieslist.com
  spf: true
hosts:
- cert_expires: Jan 27 01:23:05 2027 GMT
  host: www.angieslist.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Angie’s List Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Angie’s List, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Angie’s List
provider_slug: angieslist-com
slug: angieslist-com-domain-security
source_filename: angieslist-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.angieslist.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 01:23:05 2027 GMT\n  hsts: null\ndomains:\n- domain: angieslist.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/angieslist-com/security/angieslist-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Home Services
- Marketplace
- Contractors
- Reviews
- Consumer
---
