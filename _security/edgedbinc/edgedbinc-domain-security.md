---
api_specs:
- filename: edgedbinc-openapi-generated.yml
  format: yaml
  label: Gel Data Inc. API
  slug: edgedbinc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgedbinc/openapi/_ae-authored/edgedbinc-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: geldata.com
  spf: true
hosts:
- cert_expires: Jan 13 15:16:30 2027 GMT
  host: www.geldata.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gel Data Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gel Data Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gel Data Inc.
provider_slug: edgedbinc
slug: edgedbinc-domain-security
source_filename: edgedbinc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.geldata.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 15:16:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: geldata.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/edgedbinc/security/edgedbinc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- GraphQL
- PostgreSQL
- Open Source
- Cloud
---
