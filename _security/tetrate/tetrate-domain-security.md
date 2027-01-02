---
api_specs:
- filename: tetrate-applications-api-openapi.yml
  format: yaml
  label: Tetrate Applications API
  slug: tetrate-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tetrate/openapi/tetrate-applications-api-openapi.yml
- filename: tetrate-clusters-api-openapi.yml
  format: yaml
  label: Tetrate Clusters API
  slug: tetrate-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tetrate/openapi/tetrate-clusters-api-openapi.yml
- filename: tetrate-gateway-groups-api-openapi.yml
  format: yaml
  label: Tetrate Gateway Groups API
  slug: tetrate-gateway-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tetrate/openapi/tetrate-gateway-groups-api-openapi.yml
- filename: tetrate-organizations-api-openapi.yml
  format: yaml
  label: Tetrate Organizations API
  slug: tetrate-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tetrate/openapi/tetrate-organizations-api-openapi.yml
- filename: tetrate-rbac-api-openapi.yml
  format: yaml
  label: Tetrate RBAC API
  slug: tetrate-rbac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tetrate/openapi/tetrate-rbac-api-openapi.yml
- filename: tetrate-security-groups-api-openapi.yml
  format: yaml
  label: Tetrate Security Groups API
  slug: tetrate-security-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tetrate/openapi/tetrate-security-groups-api-openapi.yml
- filename: tetrate-tenants-api-openapi.yml
  format: yaml
  label: Tetrate Tenants API
  slug: tetrate-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tetrate/openapi/tetrate-tenants-api-openapi.yml
- filename: tetrate-traffic-groups-api-openapi.yml
  format: yaml
  label: Tetrate Traffic Groups API
  slug: tetrate-traffic-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tetrate/openapi/tetrate-traffic-groups-api-openapi.yml
- filename: tetrate-workspaces-api-openapi.yml
  format: yaml
  label: Tetrate Workspaces API
  slug: tetrate-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tetrate/openapi/tetrate-workspaces-api-openapi.yml
- filename: tetrate-apis-api-openapi.yml
  format: yaml
  label: Tetrate APIs API
  slug: tetrate-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tetrate/openapi/tetrate-apis-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tetrate.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 17:53:47 2027 GMT
  host: tetrate.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 01:13:55 2027 GMT
  host: docs.tetrate.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tetrate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tetrate, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tetrate
provider_slug: tetrate
slug: tetrate-domain-security
source_filename: tetrate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tetrate.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 17:53:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tetrate.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 01:13:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tetrate.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tetrate/security/tetrate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Enterprise
- Envoy
- Istio
- Kubernetes
- Service Mesh
---
