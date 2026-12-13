---
api_specs:
- filename: cdc-gov-app-notifications-api-openapi.yml
  format: yaml
  label: CDC App Notifications API
  slug: cdc-gov-app-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-app-notifications-api-openapi.yml
- filename: cdc-gov-code-systems-api-openapi.yml
  format: yaml
  label: CDC Code Systems API
  slug: cdc-gov-code-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-code-systems-api-openapi.yml
- filename: cdc-gov-conditions-api-openapi.yml
  format: yaml
  label: CDC Conditions API
  slug: cdc-gov-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-conditions-api-openapi.yml
- filename: cdc-gov-configurations-api-openapi.yml
  format: yaml
  label: CDC Configurations API
  slug: cdc-gov-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-configurations-api-openapi.yml
- filename: cdc-gov-events-api-openapi.yml
  format: yaml
  label: CDC Events API
  slug: cdc-gov-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-events-api-openapi.yml
- filename: cdc-gov-query-api-openapi.yml
  format: yaml
  label: CDC Query API
  slug: cdc-gov-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-query-api-openapi.yml
- filename: cdc-gov-query-connector-api-openapi-3-0-api-openapi.yml
  format: yaml
  label: CDC Query Connector API OpenAPI 3.0 API
  slug: cdc-gov-query-connector-api-openapi-3-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-query-connector-api-openapi-3-0-api-openapi.yml
- filename: cdc-gov-releases-api-openapi.yml
  format: yaml
  label: CDC Releases API
  slug: cdc-gov-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-releases-api-openapi.yml
- filename: cdc-gov-simulator-api-openapi.yml
  format: yaml
  label: CDC Simulator API
  slug: cdc-gov-simulator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-simulator-api-openapi.yml
- filename: cdc-gov-user-api-openapi.yml
  format: yaml
  label: CDC User API
  slug: cdc-gov-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cdc-gov/openapi/cdc-gov-user-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: cdc.gov
  spf: true
hosts:
- cert_expires: Jun  5 23:59:59 2027 GMT
  host: www.cdc.gov
  hsts: null
  https: true
  tls_version: TLSv1.3
- host: open.cdc.gov
  https: false
- cert_expires: Jan 27 19:49:29 2027 GMT
  host: wonder.cdc.gov
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CDC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CDC, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CDC
provider_slug: cdc-gov
slug: cdc-gov-domain-security
source_filename: cdc-gov-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cdc.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 23:59:59 2027 GMT\n  hsts: null\n- host: open.cdc.gov\n  https: false\n- host: wonder.cdc.gov\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:49:29 2027 GMT\n  hsts: null\ndomains:\n- domain: cdc.gov\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cdc-gov/security/cdc-gov-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Public Health
- Disease Surveillance
- Vaccination
- Health Statistics
- Government
- Open Data
- Environmental Health
- Mortality
- CDC WONDER
- Epidemiology
- Federal Government
- Healthcare
- Socrata
- WONDER
---
