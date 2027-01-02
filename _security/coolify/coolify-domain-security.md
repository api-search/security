---
api_specs:
- filename: coolify-applications-api-openapi.yml
  format: yaml
  label: Coolify Applications API
  slug: coolify-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-applications-api-openapi.yml
- filename: coolify-cloud-tokens-api-openapi.yml
  format: yaml
  label: Coolify Cloud Tokens API
  slug: coolify-cloud-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-cloud-tokens-api-openapi.yml
- filename: coolify-databases-api-openapi.yml
  format: yaml
  label: Coolify Databases API
  slug: coolify-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-databases-api-openapi.yml
- filename: coolify-deployments-api-openapi.yml
  format: yaml
  label: Coolify Deployments API
  slug: coolify-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-deployments-api-openapi.yml
- filename: coolify-disable-api-openapi.yml
  format: yaml
  label: Coolify Disable API
  slug: coolify-disable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-disable-api-openapi.yml
- filename: coolify-enable-api-openapi.yml
  format: yaml
  label: Coolify Enable API
  slug: coolify-enable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-enable-api-openapi.yml
- filename: coolify-github-apps-api-openapi.yml
  format: yaml
  label: Coolify GitHub Apps API
  slug: coolify-github-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-github-apps-api-openapi.yml
- filename: coolify-health-api-openapi.yml
  format: yaml
  label: Coolify Health API
  slug: coolify-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-health-api-openapi.yml
- filename: coolify-hetzner-api-openapi.yml
  format: yaml
  label: Coolify Hetzner API
  slug: coolify-hetzner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-hetzner-api-openapi.yml
- filename: coolify-mcp-api-openapi.yml
  format: yaml
  label: Coolify Mcp API
  slug: coolify-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-mcp-api-openapi.yml
- filename: coolify-private-keys-api-openapi.yml
  format: yaml
  label: Coolify Private Keys API
  slug: coolify-private-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-private-keys-api-openapi.yml
- filename: coolify-projects-api-openapi.yml
  format: yaml
  label: Coolify Projects API
  slug: coolify-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-projects-api-openapi.yml
- filename: coolify-resources-api-openapi.yml
  format: yaml
  label: Coolify Resources API
  slug: coolify-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-resources-api-openapi.yml
- filename: coolify-scheduled-tasks-api-openapi.yml
  format: yaml
  label: Coolify Scheduled Tasks API
  slug: coolify-scheduled-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-scheduled-tasks-api-openapi.yml
- filename: coolify-servers-api-openapi.yml
  format: yaml
  label: Coolify Servers API
  slug: coolify-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-servers-api-openapi.yml
- filename: coolify-services-api-openapi.yml
  format: yaml
  label: Coolify Services API
  slug: coolify-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-services-api-openapi.yml
- filename: coolify-teams-api-openapi.yml
  format: yaml
  label: Coolify Teams API
  slug: coolify-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-teams-api-openapi.yml
- filename: coolify-version-api-openapi.yml
  format: yaml
  label: Coolify Version API
  slug: coolify-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coolify/openapi/coolify-version-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coolify.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 17:53:58 2027 GMT
  host: www.coolify.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 25 17:53:58 2027 GMT
  host: coolify.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 25 17:53:58 2027 GMT
  host: app.coolify.io
  hsts: false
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
name: Coolify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coolify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Coolify
provider_slug: coolify
slug: coolify-domain-security
source_filename: coolify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.coolify.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 17:53:58 2027 GMT\n  hsts: false\n- host: coolify.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 17:53:58 2027 GMT\n  hsts: false\n- host: app.coolify.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 17:53:58 2027 GMT\n  hsts: false\ndomains:\n- domain: coolify.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coolify/security/coolify-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Platform-as-a-Service
- Self-Hosting
- Deployment
- Open Source
- Containers
- Docker
---
