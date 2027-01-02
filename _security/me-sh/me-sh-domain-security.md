---
api_specs:
- filename: me-sh-activity-api-openapi.yml
  format: yaml
  label: Mesh Activity API
  slug: me-sh-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-activity-api-openapi.yml
- filename: me-sh-contacts-api-openapi.yml
  format: yaml
  label: Mesh Contacts API
  slug: me-sh-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-contacts-api-openapi.yml
- filename: me-sh-enrichment-api-openapi.yml
  format: yaml
  label: Mesh Enrichment API
  slug: me-sh-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-enrichment-api-openapi.yml
- filename: me-sh-groups-api-openapi.yml
  format: yaml
  label: Mesh Groups API
  slug: me-sh-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-groups-api-openapi.yml
- filename: me-sh-notes-api-openapi.yml
  format: yaml
  label: Mesh Notes API
  slug: me-sh-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-notes-api-openapi.yml
- filename: me-sh-reconnect-api-openapi.yml
  format: yaml
  label: Mesh Reconnect API
  slug: me-sh-reconnect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-reconnect-api-openapi.yml
- filename: me-sh-search-api-openapi.yml
  format: yaml
  label: Mesh Search API
  slug: me-sh-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-search-api-openapi.yml
- filename: me-sh-timeline-api-openapi.yml
  format: yaml
  label: Mesh Timeline API
  slug: me-sh-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-timeline-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: me.sh
  spf: true
hosts:
- cert_expires: Feb 22 18:12:50 2027 GMT
  host: me.sh
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mesh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mesh, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mesh
provider_slug: me-sh
slug: me-sh-domain-security
source_filename: me-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: me.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 18:12:50 2027 GMT\n  hsts: false\ndomains:\n- domain: me.sh\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/me-sh/security/me-sh-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- CRM
- Personal CRM
- Contacts
- Relationship Management
- Productivity
- Networking
---
