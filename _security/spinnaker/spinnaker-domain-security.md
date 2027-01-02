---
api_specs:
- filename: spinnaker-applications-api-openapi.yml
  format: yaml
  label: Spinnaker Applications API
  slug: spinnaker-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinnaker/openapi/spinnaker-applications-api-openapi.yml
- filename: spinnaker-build-services-api-openapi.yml
  format: yaml
  label: Spinnaker Build Services API
  slug: spinnaker-build-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinnaker/openapi/spinnaker-build-services-api-openapi.yml
- filename: spinnaker-clusters-api-openapi.yml
  format: yaml
  label: Spinnaker Clusters API
  slug: spinnaker-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinnaker/openapi/spinnaker-clusters-api-openapi.yml
- filename: spinnaker-images-api-openapi.yml
  format: yaml
  label: Spinnaker Images API
  slug: spinnaker-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinnaker/openapi/spinnaker-images-api-openapi.yml
- filename: spinnaker-load-balancers-api-openapi.yml
  format: yaml
  label: Spinnaker Load Balancers API
  slug: spinnaker-load-balancers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinnaker/openapi/spinnaker-load-balancers-api-openapi.yml
- filename: spinnaker-pipelines-api-openapi.yml
  format: yaml
  label: Spinnaker Pipelines API
  slug: spinnaker-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinnaker/openapi/spinnaker-pipelines-api-openapi.yml
- filename: spinnaker-projects-api-openapi.yml
  format: yaml
  label: Spinnaker Projects API
  slug: spinnaker-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinnaker/openapi/spinnaker-projects-api-openapi.yml
- filename: spinnaker-search-api-openapi.yml
  format: yaml
  label: Spinnaker Search API
  slug: spinnaker-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinnaker/openapi/spinnaker-search-api-openapi.yml
- filename: spinnaker-tasks-api-openapi.yml
  format: yaml
  label: Spinnaker Tasks API
  slug: spinnaker-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spinnaker/openapi/spinnaker-tasks-api-openapi.yml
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
  domain: spinnaker.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 00:43:46 2027 GMT
  host: spinnaker.io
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
name: Spinnaker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spinnaker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Spinnaker
provider_slug: spinnaker
slug: spinnaker-domain-security
source_filename: spinnaker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spinnaker.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 00:43:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: spinnaker.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spinnaker/security/spinnaker-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Continuous Delivery
- Containers
- DevOps
- Multi-Cloud
- Pipelines
- CI/CD
---
