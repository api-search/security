---
api_specs:
- filename: ultimaps-com-account-api-openapi.yml
  format: yaml
  label: Ultimaps Account API
  slug: ultimaps-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultimaps-com/openapi/ultimaps-com-account-api-openapi.yml
- filename: ultimaps-com-catalog-api-openapi.yml
  format: yaml
  label: Ultimaps Catalog API
  slug: ultimaps-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultimaps-com/openapi/ultimaps-com-catalog-api-openapi.yml
- filename: ultimaps-com-renders-api-openapi.yml
  format: yaml
  label: Ultimaps Renders API
  slug: ultimaps-com-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultimaps-com/openapi/ultimaps-com-renders-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: ultimaps.com
  spf: true
hosts:
- cert_expires: Jan 23 07:37:41 2027 GMT
  host: ultimaps.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ultimaps Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ultimaps, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ultimaps
provider_slug: ultimaps-com
slug: ultimaps-com-domain-security
source_filename: ultimaps-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ultimaps.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 07:37:41 2027 GMT\n  hsts: false\ndomains:\n- domain: ultimaps.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ultimaps-com/security/ultimaps-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Mapping
- Data Visualization
- GIS
- Software-as-a-Service
- Free
---
