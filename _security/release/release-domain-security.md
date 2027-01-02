---
api_specs:
- filename: release-accounts-api-openapi.yml
  format: yaml
  label: Release Accounts API
  slug: release-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-accounts-api-openapi.yml
- filename: release-apps-api-openapi.yml
  format: yaml
  label: Release Apps API
  slug: release-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-apps-api-openapi.yml
- filename: release-builds-api-openapi.yml
  format: yaml
  label: Release Builds API
  slug: release-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-builds-api-openapi.yml
- filename: release-clusters-api-openapi.yml
  format: yaml
  label: Release Clusters API
  slug: release-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-clusters-api-openapi.yml
- filename: release-configs-api-openapi.yml
  format: yaml
  label: Release Configs API
  slug: release-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-configs-api-openapi.yml
- filename: release-deploys-api-openapi.yml
  format: yaml
  label: Release Deploys API
  slug: release-deploys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-deploys-api-openapi.yml
- filename: release-environments-api-openapi.yml
  format: yaml
  label: Release Environments API
  slug: release-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-environments-api-openapi.yml
- filename: release-instances-api-openapi.yml
  format: yaml
  label: Release Instances API
  slug: release-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-instances-api-openapi.yml
- filename: release-remote-development-api-openapi.yml
  format: yaml
  label: Release Remote Development API
  slug: release-remote-development-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/release/openapi/release-remote-development-api-openapi.yml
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
  domain: release.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 31 13:45:13 2027 GMT
  host: release.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 23:36:10 2027 GMT
  host: docs.release.com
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
- cert_expires: May 31 13:45:13 2027 GMT
  host: api.release.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Release Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Release, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Release
provider_slug: release
slug: release-domain-security
source_filename: release-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: release.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 13:45:13 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: docs.release.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:36:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.release.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 13:45:13 2027 GMT\n  hsts: null\ndomains:\n- domain: release.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/release/security/release-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Developer Tools
- Ephemeral Environments
- Platform Engineering
- Deployment
- Kubernetes
- Environments as a Service
- DevOps
- CI/CD
- AI Sandbox
---
