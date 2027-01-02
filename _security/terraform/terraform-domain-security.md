---
api_specs:
- filename: terraform-modules-api-openapi.yml
  format: yaml
  label: Terraform Modules API
  slug: terraform-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terraform/openapi/terraform-modules-api-openapi.yml
- filename: terraform-organizations-api-openapi.yml
  format: yaml
  label: Terraform Organizations API
  slug: terraform-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terraform/openapi/terraform-organizations-api-openapi.yml
- filename: terraform-policies-api-openapi.yml
  format: yaml
  label: Terraform Policies API
  slug: terraform-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terraform/openapi/terraform-policies-api-openapi.yml
- filename: terraform-projects-api-openapi.yml
  format: yaml
  label: Terraform Projects API
  slug: terraform-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terraform/openapi/terraform-projects-api-openapi.yml
- filename: terraform-runs-api-openapi.yml
  format: yaml
  label: Terraform Runs API
  slug: terraform-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terraform/openapi/terraform-runs-api-openapi.yml
- filename: terraform-state-versions-api-openapi.yml
  format: yaml
  label: Terraform State Versions API
  slug: terraform-state-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terraform/openapi/terraform-state-versions-api-openapi.yml
- filename: terraform-teams-api-openapi.yml
  format: yaml
  label: Terraform Teams API
  slug: terraform-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terraform/openapi/terraform-teams-api-openapi.yml
- filename: terraform-variables-api-openapi.yml
  format: yaml
  label: Terraform Variables API
  slug: terraform-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terraform/openapi/terraform-variables-api-openapi.yml
- filename: terraform-workspaces-api-openapi.yml
  format: yaml
  label: Terraform Workspaces API
  slug: terraform-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terraform/openapi/terraform-workspaces-api-openapi.yml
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
  domain: hashicorp.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - dropbox
  - google
  - stripe
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: terraform.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 09:36:01 2027 GMT
  host: developer.hashicorp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: registry.terraform.io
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
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: app.terraform.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Terraform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Terraform, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Terraform
provider_slug: terraform
slug: terraform-domain-security
source_filename: terraform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.hashicorp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:36:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: registry.terraform.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.terraform.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hashicorp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - dropbox\n  - google\n  - stripe\n  -\
  \ twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: terraform.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/terraform/security/terraform-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Infrastructure as Code
- Cloud Infrastructure
- DevOps
- Open Source
- HashiCorp
---
