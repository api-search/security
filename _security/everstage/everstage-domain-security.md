---
api_specs:
- filename: everstage-datasheet-api-openapi.yml
  format: yaml
  label: Everstage Datasheet API
  slug: everstage-datasheet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everstage/openapi/everstage-datasheet-api-openapi.yml
- filename: everstage-everstage-cpq-api-openapi.yml
  format: yaml
  label: Everstage Everstage CPQ API
  slug: everstage-everstage-cpq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everstage/openapi/everstage-everstage-cpq-api-openapi.yml
- filename: everstage-user-api-openapi.yml
  format: yaml
  label: Everstage User API
  slug: everstage-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everstage/openapi/everstage-user-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: everstage.com
  spf: true
hosts:
- cert_expires: Jan 27 21:47:51 2027 GMT
  host: www.everstage.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Everstage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Everstage, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Everstage
provider_slug: everstage
slug: everstage-domain-security
source_filename: everstage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.everstage.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:47:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: everstage.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/everstage/security/everstage-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sales Compensation
- Commission Tracking
- CPQ
- Revenue Operations
- Finance
- Planning
- Enterprise Software
---
