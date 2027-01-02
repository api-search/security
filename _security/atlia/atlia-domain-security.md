---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: atlia.com
  spf: true
hosts:
- cert_expires: Feb  1 23:44:17 2027 GMT
  host: www.atlia.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Atlia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atlia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Atlia
provider_slug: atlia
slug: atlia-domain-security
source_filename: atlia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.atlia.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:44:17 2027 GMT\n  hsts: false\ndomains:\n- domain: atlia.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atlia/security/atlia-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Property Management
- Short-Term Rental
- Vacation Rentals
- Hospitality
- Real Estate
- Y Combinator
---
