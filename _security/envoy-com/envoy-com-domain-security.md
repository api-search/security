---
api_specs:
- filename: envoy-com-blocklists-api-openapi.yml
  format: yaml
  label: Envoy Blocklists API
  slug: envoy-com-blocklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-blocklists-api-openapi.yml
- filename: envoy-com-companies-api-openapi.yml
  format: yaml
  label: Envoy Companies API
  slug: envoy-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-companies-api-openapi.yml
- filename: envoy-com-deliveries-api-openapi.yml
  format: yaml
  label: Envoy Deliveries API
  slug: envoy-com-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-deliveries-api-openapi.yml
- filename: envoy-com-desks-api-openapi.yml
  format: yaml
  label: Envoy Desks API
  slug: envoy-com-desks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-desks-api-openapi.yml
- filename: envoy-com-devices-api-openapi.yml
  format: yaml
  label: Envoy Devices API
  slug: envoy-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-devices-api-openapi.yml
- filename: envoy-com-employees-api-openapi.yml
  format: yaml
  label: Envoy Employees API
  slug: envoy-com-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-employees-api-openapi.yml
- filename: envoy-com-entries-api-openapi.yml
  format: yaml
  label: Envoy Entries API
  slug: envoy-com-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-entries-api-openapi.yml
- filename: envoy-com-flows-api-openapi.yml
  format: yaml
  label: Envoy Flows API
  slug: envoy-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-flows-api-openapi.yml
- filename: envoy-com-invites-api-openapi.yml
  format: yaml
  label: Envoy Invites API
  slug: envoy-com-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-invites-api-openapi.yml
- filename: envoy-com-locations-api-openapi.yml
  format: yaml
  label: Envoy Locations API
  slug: envoy-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-locations-api-openapi.yml
- filename: envoy-com-recurringinvites-api-openapi.yml
  format: yaml
  label: Envoy Recurring Invites API
  slug: envoy-com-recurringinvites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-recurringinvites-api-openapi.yml
- filename: envoy-com-reservations-api-openapi.yml
  format: yaml
  label: Envoy Reservations API
  slug: envoy-com-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-reservations-api-openapi.yml
- filename: envoy-com-spaces-api-openapi.yml
  format: yaml
  label: Envoy Spaces API
  slug: envoy-com-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-spaces-api-openapi.yml
- filename: envoy-com-work-schedules-api-openapi.yml
  format: yaml
  label: Envoy Work Schedules API
  slug: envoy-com-work-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-work-schedules-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: envoy.com
  spf: true
hosts:
- cert_expires: Jan 27 07:55:42 2027 GMT
  host: envoy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Envoy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Envoy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Envoy
provider_slug: envoy-com
slug: envoy-com-domain-security
source_filename: envoy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: envoy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 07:55:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: envoy.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/envoy-com/security/envoy-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Visitor Management
- Workplace Management
- Facilities
- Security
- Webhooks
- Integrations
---
