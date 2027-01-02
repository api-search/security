---
api_specs:
- filename: anything-assets-api-openapi.yml
  format: yaml
  label: Anything Assets API
  slug: anything-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-assets-api-openapi.yml
- filename: anything-databases-api-openapi.yml
  format: yaml
  label: Anything Databases API
  slug: anything-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-databases-api-openapi.yml
- filename: anything-deployments-api-openapi.yml
  format: yaml
  label: Anything Deployments API
  slug: anything-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-deployments-api-openapi.yml
- filename: anything-domains-api-openapi.yml
  format: yaml
  label: Anything Domains API
  slug: anything-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-domains-api-openapi.yml
- filename: anything-files-api-openapi.yml
  format: yaml
  label: Anything Files API
  slug: anything-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-files-api-openapi.yml
- filename: anything-generation-api-openapi.yml
  format: yaml
  label: Anything Generation API
  slug: anything-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-generation-api-openapi.yml
- filename: anything-logs-api-openapi.yml
  format: yaml
  label: Anything Logs API
  slug: anything-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-logs-api-openapi.yml
- filename: anything-messages-api-openapi.yml
  format: yaml
  label: Anything Messages API
  slug: anything-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-messages-api-openapi.yml
- filename: anything-mobile-api-openapi.yml
  format: yaml
  label: Anything Mobile API
  slug: anything-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-mobile-api-openapi.yml
- filename: anything-organizations-api-openapi.yml
  format: yaml
  label: Anything Organizations API
  slug: anything-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-organizations-api-openapi.yml
- filename: anything-projects-api-openapi.yml
  format: yaml
  label: Anything Projects API
  slug: anything-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-projects-api-openapi.yml
- filename: anything-secrets-api-openapi.yml
  format: yaml
  label: Anything Secrets API
  slug: anything-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-secrets-api-openapi.yml
- filename: anything-settings-api-openapi.yml
  format: yaml
  label: Anything Settings API
  slug: anything-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-settings-api-openapi.yml
- filename: anything-user-api-openapi.yml
  format: yaml
  label: Anything User API
  slug: anything-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anything/openapi/anything-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: anything.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - slack
  - stripe
hosts:
- cert_expires: Mar 13 08:54:26 2027 GMT
  host: www.anything.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: api.anything.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Anything Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anything, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Anything
provider_slug: anything
slug: anything-domain-security
source_filename: anything-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.anything.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 08:54:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.anything.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: anything.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anything/security/anything-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- App Builder
- Low-Code
- No-Code
- Developer Tools
- AI Agents
- Mobile
---
