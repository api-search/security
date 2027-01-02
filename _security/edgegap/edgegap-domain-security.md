---
api_specs:
- filename: edgegap-applications-api-openapi.yml
  format: yaml
  label: Edgegap Applications API
  slug: edgegap-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgegap/openapi/edgegap-applications-api-openapi.yml
- filename: edgegap-deployments-api-openapi.yml
  format: yaml
  label: Edgegap Deployments API
  slug: edgegap-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgegap/openapi/edgegap-deployments-api-openapi.yml
- filename: edgegap-fleets-api-openapi.yml
  format: yaml
  label: Edgegap Fleets API
  slug: edgegap-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgegap/openapi/edgegap-fleets-api-openapi.yml
- filename: edgegap-metrics-api-openapi.yml
  format: yaml
  label: Edgegap Metrics API
  slug: edgegap-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgegap/openapi/edgegap-metrics-api-openapi.yml
- filename: edgegap-relays-api-openapi.yml
  format: yaml
  label: Edgegap Relays API
  slug: edgegap-relays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgegap/openapi/edgegap-relays-api-openapi.yml
- filename: edgegap-sessions-api-openapi.yml
  format: yaml
  label: Edgegap Sessions API
  slug: edgegap-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgegap/openapi/edgegap-sessions-api-openapi.yml
- filename: edgegap-container-registry-api-openapi.yml
  format: yaml
  label: Edgegap Container Registry API
  slug: edgegap-container-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgegap/openapi/edgegap-container-registry-api-openapi.yml
- filename: edgegap-deployment-tags-api-openapi.yml
  format: yaml
  label: Edgegap Deployment Tags API
  slug: edgegap-deployment-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgegap/openapi/edgegap-deployment-tags-api-openapi.yml
- filename: edgegap-endpoint-storage-api-openapi.yml
  format: yaml
  label: Edgegap Endpoint Storage API
  slug: edgegap-endpoint-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgegap/openapi/edgegap-endpoint-storage-api-openapi.yml
- filename: edgegap-ip-lookup-api-openapi.yml
  format: yaml
  label: Edgegap IP Lookup API
  slug: edgegap-ip-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgegap/openapi/edgegap-ip-lookup-api-openapi.yml
- filename: edgegap-locations-api-openapi.yml
  format: yaml
  label: Edgegap Locations API
  slug: edgegap-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgegap/openapi/edgegap-locations-api-openapi.yml
- filename: edgegap-report-deployment-api-openapi.yml
  format: yaml
  label: Edgegap Report Deployment API
  slug: edgegap-report-deployment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgegap/openapi/edgegap-report-deployment-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: edgegap.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Jan 25 19:58:37 2027 GMT
  host: edgegap.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 00:13:27 2027 GMT
  host: docs.edgegap.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 12 14:05:31 2027 GMT
  host: api.edgegap.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Edgegap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Edgegap, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Edgegap
provider_slug: edgegap
slug: edgegap-domain-security
source_filename: edgegap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: edgegap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 19:58:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.edgegap.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:13:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.edgegap.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 14:05:31 2027 GMT\n  hsts: null\ndomains:\n- domain: edgegap.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n \
  \ mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/edgegap/security/edgegap-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Game Servers
- Edge Computing
- Matchmaking
- Hosting
- Container Orchestration
---
