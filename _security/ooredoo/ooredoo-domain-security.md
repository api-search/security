---
api_specs:
- filename: ooredoo-oauth-api-openapi.yml
  format: yaml
  label: Ooredoo OAuth API
  slug: ooredoo-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ooredoo/openapi/ooredoo-oauth-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: ooredoo.com
  spf: true
hosts:
- cert_expires: Feb 14 03:38:40 2027 GMT
  host: developer.ooredoo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 17 21:59:28 2027 GMT
  host: api.ooredoo.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ooredoo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ooredoo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ooredoo
provider_slug: ooredoo
slug: ooredoo-domain-security
source_filename: ooredoo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.ooredoo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:38:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ooredoo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 21:59:28 2027 GMT\n  hsts: null\ndomains:\n- domain: ooredoo.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ooredoo/security/ooredoo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
