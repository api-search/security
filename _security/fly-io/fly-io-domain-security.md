---
api_specs:
- filename: fly-io-machines-api-openapi.yml
  format: yaml
  label: Fly.io Machines API
  slug: machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-machines-api-openapi.yml
- filename: fly-io-extensions-api-openapi.yml
  format: yaml
  label: Fly.io Extensions API
  slug: extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-extensions-api-openapi.yml
- filename: fly-io-apps-api-openapi.yml
  format: yaml
  label: fly-io Apps API
  slug: fly-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-apps-api-openapi.yml
- filename: fly-io-sso-api-openapi.yml
  format: yaml
  label: fly-io SSO API
  slug: fly-io-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-sso-api-openapi.yml
- filename: fly-io-tokens-api-openapi.yml
  format: yaml
  label: fly-io Tokens API
  slug: fly-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-tokens-api-openapi.yml
- filename: fly-io-volumes-api-openapi.yml
  format: yaml
  label: fly-io Volumes API
  slug: fly-io-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-volumes-api-openapi.yml
- filename: fly-io-webhooks-api-openapi.yml
  format: yaml
  label: fly-io Webhooks API
  slug: fly-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-webhooks-api-openapi.yml
- filename: fly-io-oauth-api-openapi.yml
  format: yaml
  label: Fly Io O Auth API
  slug: fly-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-oauth-api-openapi.yml
- filename: fly-io-organizations-api-openapi.yml
  format: yaml
  label: Fly Io Organizations API
  slug: fly-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-organizations-api-openapi.yml
- filename: fly-io-platform-api-openapi.yml
  format: yaml
  label: Fly Io Platform API
  slug: fly-io-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-platform-api-openapi.yml
- filename: fly-io-postgres-clusters-api-openapi.yml
  format: yaml
  label: Fly Io Postgres Clusters API
  slug: fly-io-postgres-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-postgres-clusters-api-openapi.yml
- filename: fly-io-secrets-api-openapi.yml
  format: yaml
  label: Fly Io Secrets API
  slug: fly-io-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-secrets-api-openapi.yml
- filename: fly-io-tls-certificates-api-openapi.yml
  format: yaml
  label: Fly Io TLS Certificates API
  slug: fly-io-tls-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-tls-certificates-api-openapi.yml
- filename: fly-io-mpp-api-openapi.yml
  format: yaml
  label: Fly Io Mpp API
  slug: fly-io-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-mpp-api-openapi.yml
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
  domain: fly.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: machines.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 23:24:21 2027 GMT
  host: fly.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 11:43:22 2027 GMT
  host: api.machines.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 11:42:21 2027 GMT
  host: api.fly.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fly Io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fly Io, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fly Io
provider_slug: fly-io
slug: fly-io-domain-security
source_filename: fly-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fly.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:24:21 2027 GMT\n  hsts: false\n- host: api.machines.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 11:43:22 2027 GMT\n  hsts: null\n- host: api.fly.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 11:42:21 2027 GMT\n  hsts: null\ndomains:\n- domain: fly.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: machines.dev\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fly-io/security/fly-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Platform
- Infrastructure
- Edge Computing
- Networking
- Hosting
- Deployment
- Serverless
---
