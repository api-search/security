---
api_specs:
- filename: claimkit-admin-api-openapi.yml
  format: yaml
  label: ClaimKit Admin API
  slug: claimkit-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-admin-api-openapi.yml
- filename: claimkit-asana-api-openapi.yml
  format: yaml
  label: ClaimKit Asana API
  slug: claimkit-asana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-asana-api-openapi.yml
- filename: claimkit-au-rd-apportionment-api-openapi.yml
  format: yaml
  label: ClaimKit Au Rd Apportionment API
  slug: claimkit-au-rd-apportionment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-au-rd-apportionment-api-openapi.yml
- filename: claimkit-au-rd-tracking-api-openapi.yml
  format: yaml
  label: ClaimKit Au Rd Tracking API
  slug: claimkit-au-rd-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-au-rd-tracking-api-openapi.yml
- filename: claimkit-auth-api-openapi.yml
  format: yaml
  label: ClaimKit Auth API
  slug: claimkit-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-auth-api-openapi.yml
- filename: claimkit-bitbucket-api-openapi.yml
  format: yaml
  label: ClaimKit Bitbucket API
  slug: claimkit-bitbucket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-bitbucket-api-openapi.yml
- filename: claimkit-claim-types-api-openapi.yml
  format: yaml
  label: ClaimKit Claim Types API
  slug: claimkit-claim-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-claim-types-api-openapi.yml
- filename: claimkit-claimkit-api-api-openapi.yml
  format: yaml
  label: ClaimKit ClaimKit API
  slug: claimkit-claimkit-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-claimkit-api-api-openapi.yml
- filename: claimkit-claims-api-openapi.yml
  format: yaml
  label: ClaimKit Claims API
  slug: claimkit-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-claims-api-openapi.yml
- filename: claimkit-companies-api-openapi.yml
  format: yaml
  label: ClaimKit Companies API
  slug: claimkit-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-companies-api-openapi.yml
- filename: claimkit-expenditures-api-openapi.yml
  format: yaml
  label: ClaimKit Expenditures API
  slug: claimkit-expenditures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-expenditures-api-openapi.yml
- filename: claimkit-files-api-openapi.yml
  format: yaml
  label: ClaimKit Files API
  slug: claimkit-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-files-api-openapi.yml
- filename: claimkit-health-api-openapi.yml
  format: yaml
  label: ClaimKit Health API
  slug: claimkit-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-health-api-openapi.yml
- filename: claimkit-leads-api-openapi.yml
  format: yaml
  label: ClaimKit Leads API
  slug: claimkit-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-leads-api-openapi.yml
- filename: claimkit-notifications-api-openapi.yml
  format: yaml
  label: ClaimKit Notifications API
  slug: claimkit-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-notifications-api-openapi.yml
- filename: claimkit-rd-schedule-api-openapi.yml
  format: yaml
  label: ClaimKit Rd Schedule API
  slug: claimkit-rd-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-rd-schedule-api-openapi.yml
- filename: claimkit-webhooks-api-openapi.yml
  format: yaml
  label: ClaimKit Webhooks API
  slug: claimkit-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-webhooks-api-openapi.yml
- filename: claimkit-workspaces-api-openapi.yml
  format: yaml
  label: ClaimKit Workspaces API
  slug: claimkit-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claimkit/openapi/claimkit-workspaces-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: claimkit.co
  spf: true
hosts:
- cert_expires: Mar  7 23:18:44 2027 GMT
  host: claimkit.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ClaimKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClaimKit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ClaimKit
provider_slug: claimkit
slug: claimkit-domain-security
source_filename: claimkit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: claimkit.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:18:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: claimkit.co\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/claimkit/security/claimkit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- R&D Tax Credits
- Tech Company Finance
- Y Combinator
---
