---
api_specs:
- filename: everdays-core-openapi-generated.yml
  format: yaml
  label: Everdays core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everdays/openapi/_ae-authored/everdays-core-openapi-generated.yml
- filename: everdays-general-openapi-generated.yml
  format: yaml
  label: Everdays general API
  slug: general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everdays/openapi/_ae-authored/everdays-general-openapi-generated.yml
- filename: everdays-v2-openapi-generated.yml
  format: yaml
  label: Everdays v2 API
  slug: v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everdays/openapi/_ae-authored/everdays-v2-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: everdays.com
  spf: true
hosts:
- cert_expires: Feb  3 11:45:48 2027 GMT
  host: www.everdays.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Everdays Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Everdays, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Everdays
provider_slug: everdays
slug: everdays-domain-security
source_filename: everdays-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.everdays.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:45:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: everdays.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/everdays/security/everdays-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Life Insurance
- Whole Life
- Term Life
- Digital Insurance
- Consumer Insurance
---
