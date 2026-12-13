---
api_specs:
- filename: home-depot-retail-api-openapi.yml
  format: yaml
  label: home-depot Retail API
  slug: home-depot-retail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/home-depot/openapi/home-depot-retail-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: homedepot.com
  spf: true
hosts:
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: homedepot.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- host: developer.homedepot.com
  https: false
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: api.homedepot.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: The Home Depot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Home Depot, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Home Depot
provider_slug: home-depot
slug: home-depot-domain-security
source_filename: home-depot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: homedepot.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\n- host: developer.homedepot.com\n  https: false\n- host: api.homedepot.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: homedepot.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/home-depot/security/home-depot-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Fortune 100
- Retail
- Home Improvement
- DIY
- Construction
- E-Commerce
---
