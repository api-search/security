---
api_specs:
- filename: stabledrop-me-authorization-api-openapi.yml
  format: yaml
  label: Stabledrop Authorization API
  slug: stabledrop-me-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-authorization-api-openapi.yml
- filename: stabledrop-me-escrow-api-openapi.yml
  format: yaml
  label: Stabledrop Escrow API
  slug: stabledrop-me-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-escrow-api-openapi.yml
- filename: stabledrop-me-health-api-openapi.yml
  format: yaml
  label: Stabledrop Health API
  slug: stabledrop-me-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-health-api-openapi.yml
- filename: stabledrop-me-parties-api-openapi.yml
  format: yaml
  label: Stabledrop Parties API
  slug: stabledrop-me-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-parties-api-openapi.yml
- filename: stabledrop-me-prepare-api-openapi.yml
  format: yaml
  label: Stabledrop Prepare API
  slug: stabledrop-me-prepare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-prepare-api-openapi.yml
- filename: stabledrop-me-request-api-openapi.yml
  format: yaml
  label: Stabledrop Request API
  slug: stabledrop-me-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-request-api-openapi.yml
- filename: stabledrop-me-requests-api-openapi.yml
  format: yaml
  label: Stabledrop Requests API
  slug: stabledrop-me-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-requests-api-openapi.yml
- filename: stabledrop-me-reserve-api-openapi.yml
  format: yaml
  label: Stabledrop Reserve API
  slug: stabledrop-me-reserve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-reserve-api-openapi.yml
- filename: stabledrop-me-settle-api-openapi.yml
  format: yaml
  label: Stabledrop Settle API
  slug: stabledrop-me-settle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-settle-api-openapi.yml
- filename: stabledrop-me-well-known-api-openapi.yml
  format: yaml
  label: Stabledrop .well Known API
  slug: stabledrop-me-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-well-known-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: stabledrop.me
  spf: true
hosts:
- cert_expires: Feb 23 00:03:24 2027 GMT
  host: stabledrop.me
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stabledrop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stabledrop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stabledrop
provider_slug: stabledrop-me
slug: stabledrop-me-domain-security
source_filename: stabledrop-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stabledrop.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 00:03:24 2027 GMT\n  hsts: false\ndomains:\n- domain: stabledrop.me\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stabledrop-me/security/stabledrop-me-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Payments
- Fintech
- Escrow
---
