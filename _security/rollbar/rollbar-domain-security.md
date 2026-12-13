---
api_specs:
- filename: rollbar-webhooks-asyncapi.yml
  format: yaml
  label: Rollbar Webhooks
  slug: rollbar-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/rollbar/asyncapi/rollbar-webhooks-asyncapi.yml
- filename: rollbar-access-tokens-api-openapi.yml
  format: yaml
  label: Rollbar Access Tokens API
  slug: rollbar-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-access-tokens-api-openapi.yml
- filename: rollbar-deploys-api-openapi.yml
  format: yaml
  label: Rollbar Deploys API
  slug: rollbar-deploys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-deploys-api-openapi.yml
- filename: rollbar-invites-api-openapi.yml
  format: yaml
  label: Rollbar Invites API
  slug: rollbar-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-invites-api-openapi.yml
- filename: rollbar-items-api-openapi.yml
  format: yaml
  label: Rollbar Items API
  slug: rollbar-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-items-api-openapi.yml
- filename: rollbar-items-metrics-api-openapi.yml
  format: yaml
  label: Rollbar Items Metrics API
  slug: rollbar-items-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-items-metrics-api-openapi.yml
- filename: rollbar-notifications-api-openapi.yml
  format: yaml
  label: Rollbar Notifications API
  slug: rollbar-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-notifications-api-openapi.yml
- filename: rollbar-occurrences-api-openapi.yml
  format: yaml
  label: Rollbar Occurrences API
  slug: rollbar-occurrences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-occurrences-api-openapi.yml
- filename: rollbar-occurrences-metrics-api-openapi.yml
  format: yaml
  label: Rollbar Occurrences Metrics API
  slug: rollbar-occurrences-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-occurrences-metrics-api-openapi.yml
- filename: rollbar-projects-api-openapi.yml
  format: yaml
  label: Rollbar Projects API
  slug: rollbar-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-projects-api-openapi.yml
- filename: rollbar-resolution-time-metrics-api-openapi.yml
  format: yaml
  label: Rollbar Resolution Time Metrics API
  slug: rollbar-resolution-time-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-resolution-time-metrics-api-openapi.yml
- filename: rollbar-rql-jobs-api-openapi.yml
  format: yaml
  label: Rollbar RQL Jobs API
  slug: rollbar-rql-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-rql-jobs-api-openapi.yml
- filename: rollbar-source-maps-api-openapi.yml
  format: yaml
  label: Rollbar Source Maps API
  slug: rollbar-source-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-source-maps-api-openapi.yml
- filename: rollbar-teams-api-openapi.yml
  format: yaml
  label: Rollbar Teams API
  slug: rollbar-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-teams-api-openapi.yml
- filename: rollbar-users-api-openapi.yml
  format: yaml
  label: Rollbar Users API
  slug: rollbar-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollbar/openapi/rollbar-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: rollbar.com
  spf: true
hosts:
- cert_expires: Feb  4 21:30:56 2027 GMT
  host: rollbar.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- host: explorer.docs.rollbar.com
  https: false
- cert_expires: Jan 28 14:29:32 2027 GMT
  host: docs.rollbar.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rollbar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rollbar, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Rollbar
provider_slug: rollbar
slug: rollbar-domain-security
source_filename: rollbar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rollbar.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 21:30:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: explorer.docs.rollbar.com\n  https: false\n- host: docs.rollbar.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:29:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rollbar.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rollbar/security/rollbar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Error Tracking
- Monitoring
- Debugging
- DevOps
- Application Performance
- Developer Tools
---
