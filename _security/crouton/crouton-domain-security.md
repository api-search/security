---
api_specs:
- filename: crouton-badges-api-openapi.yml
  format: yaml
  label: Crouton Badges API
  slug: crouton-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-badges-api-openapi.yml
- filename: crouton-lists-api-openapi.yml
  format: yaml
  label: Crouton Lists API
  slug: crouton-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-lists-api-openapi.yml
- filename: crouton-locations-api-openapi.yml
  format: yaml
  label: Crouton Locations API
  slug: crouton-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-locations-api-openapi.yml
- filename: crouton-open-headcount-api-openapi.yml
  format: yaml
  label: Crouton Open Headcount API
  slug: crouton-open-headcount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-open-headcount-api-openapi.yml
- filename: crouton-org-views-api-openapi.yml
  format: yaml
  label: Crouton Org Views API
  slug: crouton-org-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-org-views-api-openapi.yml
- filename: crouton-organization-api-openapi.yml
  format: yaml
  label: Crouton Organization API
  slug: crouton-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-organization-api-openapi.yml
- filename: crouton-people-views-api-openapi.yml
  format: yaml
  label: Crouton People Views API
  slug: crouton-people-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-people-views-api-openapi.yml
- filename: crouton-profiles-api-openapi.yml
  format: yaml
  label: Crouton Profiles API
  slug: crouton-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-profiles-api-openapi.yml
- filename: crouton-teams-api-openapi.yml
  format: yaml
  label: Crouton Teams API
  slug: crouton-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-teams-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: usecrouton.com
  spf: true
hosts:
- cert_expires: Feb  1 20:07:29 2027 GMT
  host: usecrouton.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Crouton Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crouton, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Crouton
provider_slug: crouton
slug: crouton-domain-security
source_filename: crouton-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usecrouton.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:07:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usecrouton.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crouton/security/crouton-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Operations
- Org Data
- People Operations
- Resource Allocation
- Workforce Planning
- MCP
---
