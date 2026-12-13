---
api_specs:
- filename: arctic-wolf-attachment-api-openapi.yml
  format: yaml
  label: Arctic Wolf Attachment API
  slug: arctic-wolf-attachment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arctic-wolf/openapi/arctic-wolf-attachment-api-openapi.yml
- filename: arctic-wolf-comment-api-openapi.yml
  format: yaml
  label: Arctic Wolf Comment API
  slug: arctic-wolf-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arctic-wolf/openapi/arctic-wolf-comment-api-openapi.yml
- filename: arctic-wolf-ticket-api-openapi.yml
  format: yaml
  label: Arctic Wolf Ticket API
  slug: arctic-wolf-ticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arctic-wolf/openapi/arctic-wolf-ticket-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: arcticwolf.com
  spf: true
hosts:
- cert_expires: Jan 16 23:59:59 2027 GMT
  host: www.arcticwolf.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 16 14:40:20 2027 GMT
  host: portal.arcticwolf.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: docs.arcticwolf.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Arctic Wolf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arctic Wolf, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Arctic Wolf
provider_slug: arctic-wolf
slug: arctic-wolf-domain-security
source_filename: arctic-wolf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.arcticwolf.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: portal.arcticwolf.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 14:40:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.arcticwolf.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: arcticwolf.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arctic-wolf/security/arctic-wolf-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Cybersecurity
- Managed Detection and Response
- Security Operations
- Threat Intelligence
- Ticketing
- Endpoint Security
- SOC
---
