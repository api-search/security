---
api_specs:
- filename: unkey-analytics-api-openapi.yml
  format: yaml
  label: Unkey Analytics API
  slug: unkey-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-analytics-api-openapi.yml
- filename: unkey-deploy-api-openapi.yml
  format: yaml
  label: Unkey Deploy API
  slug: unkey-deploy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-deploy-api-openapi.yml
- filename: unkey-identities-api-openapi.yml
  format: yaml
  label: Unkey Identities API
  slug: unkey-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-identities-api-openapi.yml
- filename: unkey-keys-api-openapi.yml
  format: yaml
  label: Unkey Keys API
  slug: unkey-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-keys-api-openapi.yml
- filename: unkey-liveness-api-openapi.yml
  format: yaml
  label: Unkey Liveness API
  slug: unkey-liveness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-liveness-api-openapi.yml
- filename: unkey-permissions-api-openapi.yml
  format: yaml
  label: Unkey Permissions API
  slug: unkey-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-permissions-api-openapi.yml
- filename: unkey-apis-api-openapi.yml
  format: yaml
  label: Unkey APIS API
  slug: unkey-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-apis-api-openapi.yml
- filename: unkey-apps-api-openapi.yml
  format: yaml
  label: Unkey Apps API
  slug: unkey-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-apps-api-openapi.yml
- filename: unkey-cli-api-openapi.yml
  format: yaml
  label: Unkey Cli API
  slug: unkey-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-cli-api-openapi.yml
- filename: unkey-connections-api-openapi.yml
  format: yaml
  label: Unkey Connections API
  slug: unkey-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-connections-api-openapi.yml
- filename: unkey-databases-api-openapi.yml
  format: yaml
  label: Unkey Databases API
  slug: unkey-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-databases-api-openapi.yml
- filename: unkey-deployments-api-openapi.yml
  format: yaml
  label: Unkey Deployments API
  slug: unkey-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-deployments-api-openapi.yml
- filename: unkey-domains-api-openapi.yml
  format: yaml
  label: Unkey Domains API
  slug: unkey-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-domains-api-openapi.yml
- filename: unkey-environments-api-openapi.yml
  format: yaml
  label: Unkey Environments API
  slug: unkey-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-environments-api-openapi.yml
- filename: unkey-gateway-api-openapi.yml
  format: yaml
  label: Unkey Gateway API
  slug: unkey-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-gateway-api-openapi.yml
- filename: unkey-github-api-openapi.yml
  format: yaml
  label: Unkey GitHub API
  slug: unkey-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-github-api-openapi.yml
- filename: unkey-integrations-api-openapi.yml
  format: yaml
  label: Unkey Integrations API
  slug: unkey-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-integrations-api-openapi.yml
- filename: unkey-logs-api-openapi.yml
  format: yaml
  label: Unkey Logs API
  slug: unkey-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-logs-api-openapi.yml
- filename: unkey-portal-api-openapi.yml
  format: yaml
  label: Unkey Portal API
  slug: unkey-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-portal-api-openapi.yml
- filename: unkey-projects-api-openapi.yml
  format: yaml
  label: Unkey Projects API
  slug: unkey-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-projects-api-openapi.yml
- filename: unkey-rootkeys-api-openapi.yml
  format: yaml
  label: Unkey Root Keys API
  slug: unkey-rootkeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-rootkeys-api-openapi.yml
- filename: unkey-workspace-api-openapi.yml
  format: yaml
  label: Unkey Workspace API
  slug: unkey-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-workspace-api-openapi.yml
- filename: unkey-rate-limit-api-openapi.yml
  format: yaml
  label: Unkey Rate Limit API
  slug: unkey-rate-limit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unkey/openapi/unkey-rate-limit-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unkey.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - notion
  - slack
hosts:
- cert_expires: Mar 16 16:12:43 2027 GMT
  host: www.unkey.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: api.unkey.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Unkey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unkey, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Unkey
provider_slug: unkey
slug: unkey-domain-security
source_filename: unkey-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unkey.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 16:12:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.unkey.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: unkey.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - notion\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unkey/security/unkey-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- APIKeys
- Rate Limiting
- Authentication
- Developer Platform
- Access Control
- Identity
- Analytics
---
