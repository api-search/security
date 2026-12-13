---
api_specs:
- filename: songlinks-io-lookup-api-openapi.yml
  format: yaml
  label: Songlinks Lookup API
  slug: songlinks-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songlinks-io/openapi/songlinks-io-lookup-api-openapi.yml
- filename: songlinks-io-persons-api-openapi.yml
  format: yaml
  label: Songlinks Persons API
  slug: songlinks-io-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songlinks-io/openapi/songlinks-io-persons-api-openapi.yml
- filename: songlinks-io-service-api-openapi.yml
  format: yaml
  label: Songlinks Service API
  slug: songlinks-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songlinks-io/openapi/songlinks-io-service-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: songlinks.io
  spf: true
hosts:
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: songlinks.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Songlinks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Songlinks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Songlinks
provider_slug: songlinks-io
slug: songlinks-io-domain-security
source_filename: songlinks-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: songlinks.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: songlinks.io\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/songlinks-io/security/songlinks-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Songwriter
- Music Rights
- Lookup
- Free
- Beta
---
