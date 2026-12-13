---
api_specs:
- filename: thirdmade-net-shelf-api-openapi.yml
  format: yaml
  label: ThirdMade Shelf API
  slug: thirdmade-net-shelf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdmade-net/openapi/thirdmade-net-shelf-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: thirdmade.net
  spf: true
hosts:
- cert_expires: Feb 12 20:40:00 2027 GMT
  host: thirdmade.net
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ThirdMade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ThirdMade, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ThirdMade
provider_slug: thirdmade-net
slug: thirdmade-net-domain-security
source_filename: thirdmade-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thirdmade.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:40:00 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: thirdmade.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thirdmade-net/security/thirdmade-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
