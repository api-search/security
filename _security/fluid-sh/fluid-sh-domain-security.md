---
api_specs:
- filename: fluid-sh-before-a-job-api-openapi.yml
  format: yaml
  label: Fluid Before a job API
  slug: fluid-sh-before-a-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-before-a-job-api-openapi.yml
- filename: fluid-sh-identity-api-openapi.yml
  format: yaml
  label: Fluid Identity API
  slug: fluid-sh-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-identity-api-openapi.yml
- filename: fluid-sh-jobs-api-openapi.yml
  format: yaml
  label: Fluid Jobs API
  slug: fluid-sh-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-jobs-api-openapi.yml
- filename: fluid-sh-money-api-openapi.yml
  format: yaml
  label: Fluid Money API
  slug: fluid-sh-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-money-api-openapi.yml
- filename: fluid-sh-open-routes-api-openapi.yml
  format: yaml
  label: Fluid Open routes API
  slug: fluid-sh-open-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-open-routes-api-openapi.yml
- filename: fluid-sh-secrets-api-openapi.yml
  format: yaml
  label: Fluid Secrets API
  slug: fluid-sh-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-secrets-api-openapi.yml
- filename: fluid-sh-webhooks-api-openapi.yml
  format: yaml
  label: Fluid Webhooks API
  slug: fluid-sh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-sh/openapi/fluid-sh-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: fluid.sh
  spf: true
hosts:
- cert_expires: Jun 23 01:19:01 2027 GMT
  host: fluid.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fluid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fluid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fluid
provider_slug: fluid-sh
slug: fluid-sh-domain-security
source_filename: fluid-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fluid.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 01:19:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fluid.sh\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fluid-sh/security/fluid-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- GPU Compute
- AI Infrastructure
- Machine Learning Training
- Cloud Computing
- Python
- Check Pointing
- Y Combinator
---
