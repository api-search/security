---
api_specs:
- filename: restplass-no-services-api-openapi.yml
  format: yaml
  label: Restplass Services API
  slug: restplass-no-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restplass-no/openapi/restplass-no-services-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: restplass.no
  spf: true
hosts:
- cert_expires: Jan 28 12:14:46 2027 GMT
  host: restplass.no
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Restplass Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Restplass, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Restplass
provider_slug: restplass-no
slug: restplass-no-domain-security
source_filename: restplass-no-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: restplass.no\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:14:46 2027 GMT\n  hsts: false\ndomains:\n- domain: restplass.no\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/restplass-no/security/restplass-no-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Travel
- Marketplace
- Norway
- Charter
- Package Travel
---
