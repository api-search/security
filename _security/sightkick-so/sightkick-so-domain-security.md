---
api_specs:
- filename: sightkick-so-account-api-openapi.yml
  format: yaml
  label: Sightkick Account API
  slug: sightkick-so-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightkick-so/openapi/sightkick-so-account-api-openapi.yml
- filename: sightkick-so-catalog-api-openapi.yml
  format: yaml
  label: Sightkick Catalog API
  slug: sightkick-so-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightkick-so/openapi/sightkick-so-catalog-api-openapi.yml
- filename: sightkick-so-changes-api-openapi.yml
  format: yaml
  label: Sightkick Changes API
  slug: sightkick-so-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightkick-so/openapi/sightkick-so-changes-api-openapi.yml
- filename: sightkick-so-reads-api-openapi.yml
  format: yaml
  label: Sightkick Reads API
  slug: sightkick-so-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightkick-so/openapi/sightkick-so-reads-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sightkick.so
  spf: true
hosts:
- cert_expires: Jan 23 17:24:24 2027 GMT
  host: sightkick.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sightkick Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sightkick, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sightkick
provider_slug: sightkick-so
slug: sightkick-so-domain-security
source_filename: sightkick-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sightkick.so\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 17:24:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sightkick.so\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sightkick-so/security/sightkick-so-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SEO
- AI Agents
- Keyword Research
- Content Publishing
- Geo
- Search Visibility
---
