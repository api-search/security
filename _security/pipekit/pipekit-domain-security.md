---
api_specs:
- filename: pipekit-accounts-api-openapi.yml
  format: yaml
  label: Pipekit Accounts API
  slug: pipekit-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-accounts-api-openapi.yml
- filename: pipekit-clusters-api-openapi.yml
  format: yaml
  label: Pipekit Clusters API
  slug: pipekit-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-clusters-api-openapi.yml
- filename: pipekit-cron-workflows-api-openapi.yml
  format: yaml
  label: Pipekit Cron Workflows API
  slug: pipekit-cron-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-cron-workflows-api-openapi.yml
- filename: pipekit-internal-api-openapi.yml
  format: yaml
  label: Pipekit Internal API
  slug: pipekit-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-internal-api-openapi.yml
- filename: pipekit-invitations-api-openapi.yml
  format: yaml
  label: Pipekit Invitations API
  slug: pipekit-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-invitations-api-openapi.yml
- filename: pipekit-organizations-api-openapi.yml
  format: yaml
  label: Pipekit Organizations API
  slug: pipekit-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-organizations-api-openapi.yml
- filename: pipekit-permissions-api-openapi.yml
  format: yaml
  label: Pipekit Permissions API
  slug: pipekit-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-permissions-api-openapi.yml
- filename: pipekit-pipes-api-openapi.yml
  format: yaml
  label: Pipekit Pipes API
  slug: pipekit-pipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-pipes-api-openapi.yml
- filename: pipekit-private-api-openapi.yml
  format: yaml
  label: Pipekit Private API
  slug: pipekit-private-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-private-api-openapi.yml
- filename: pipekit-prometheus-api-openapi.yml
  format: yaml
  label: Pipekit Prometheus API
  slug: pipekit-prometheus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-prometheus-api-openapi.yml
- filename: pipekit-registry-credentials-api-openapi.yml
  format: yaml
  label: Pipekit Registry Credentials API
  slug: pipekit-registry-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-registry-credentials-api-openapi.yml
- filename: pipekit-runs-api-openapi.yml
  format: yaml
  label: Pipekit Runs API
  slug: pipekit-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-runs-api-openapi.yml
- filename: pipekit-templates-api-openapi.yml
  format: yaml
  label: Pipekit Templates API
  slug: pipekit-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-templates-api-openapi.yml
- filename: pipekit-users-api-openapi.yml
  format: yaml
  label: Pipekit Users API
  slug: pipekit-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-users-api-openapi.yml
- filename: pipekit-workflows-api-openapi.yml
  format: yaml
  label: Pipekit Workflows API
  slug: pipekit-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipekit/openapi/pipekit-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pipekit.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jul  4 02:42:03 2027 GMT
  host: pipekit.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pipekit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pipekit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Pipekit
provider_slug: pipekit
slug: pipekit-domain-security
source_filename: pipekit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pipekit.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  4 02:42:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pipekit.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pipekit/security/pipekit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Argo Workflows
- Kubernetes
- Data Pipeline
- Workflow Orchestration
- CI/CD
- DevOps
- MCP
---
