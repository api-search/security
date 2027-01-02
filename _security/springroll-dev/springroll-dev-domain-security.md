---
api_specs:
- filename: springroll-dev-applications-api-openapi.yml
  format: yaml
  label: SpringRoll Applications API
  slug: springroll-dev-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-applications-api-openapi.yml
- filename: springroll-dev-approvals-api-openapi.yml
  format: yaml
  label: SpringRoll Approvals API
  slug: springroll-dev-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-approvals-api-openapi.yml
- filename: springroll-dev-audit-api-openapi.yml
  format: yaml
  label: SpringRoll Audit API
  slug: springroll-dev-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-audit-api-openapi.yml
- filename: springroll-dev-data-access-api-openapi.yml
  format: yaml
  label: SpringRoll Data access API
  slug: springroll-dev-data-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-data-access-api-openapi.yml
- filename: springroll-dev-deployments-api-openapi.yml
  format: yaml
  label: SpringRoll Deployments API
  slug: springroll-dev-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-deployments-api-openapi.yml
- filename: springroll-dev-discovery-api-openapi.yml
  format: yaml
  label: SpringRoll Discovery API
  slug: springroll-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-discovery-api-openapi.yml
- filename: springroll-dev-mcp-api-openapi.yml
  format: yaml
  label: SpringRoll MCP API
  slug: springroll-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-mcp-api-openapi.yml
- filename: springroll-dev-releases-api-openapi.yml
  format: yaml
  label: SpringRoll Releases API
  slug: springroll-dev-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-releases-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: springroll.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 14:06:29 2027 GMT
  host: springroll.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SpringRoll Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpringRoll, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SpringRoll
provider_slug: springroll-dev
slug: springroll-dev-domain-security
source_filename: springroll-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: springroll.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 14:06:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: springroll.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/springroll-dev/security/springroll-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Platform
- Artificial Intelligence
- Deployment
- Internal Apps
- Security
---
