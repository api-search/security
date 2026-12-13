---
api_specs:
- filename: perses-dashboards-api-openapi.yml
  format: yaml
  label: Perses Dashboards API
  slug: perses-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perses/openapi/perses-dashboards-api-openapi.yml
- filename: perses-global-datasources-api-openapi.yml
  format: yaml
  label: Perses Global Datasources API
  slug: perses-global-datasources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perses/openapi/perses-global-datasources-api-openapi.yml
- filename: perses-projects-api-openapi.yml
  format: yaml
  label: Perses Projects API
  slug: perses-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perses/openapi/perses-projects-api-openapi.yml
- filename: perses-data-sources-api-openapi.yml
  format: yaml
  label: Perses Data Sources API
  slug: perses-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perses/openapi/perses-data-sources-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: perses.dev
  spf: false
hosts:
- cert_expires: Jan 18 20:01:50 2027 GMT
  host: perses.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Perses Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Perses, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Perses
provider_slug: perses
slug: perses-domain-security
source_filename: perses-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: perses.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 20:01:50 2027 GMT\n  hsts: false\ndomains:\n- domain: perses.dev\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perses/security/perses-domain-security.yml
summary_line: TLSv1.3
tags:
- CNCF
- Dashboards
- Monitoring
- Observability
- Open Source
- Time Series
- Visualization
---
