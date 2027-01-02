---
api_specs:
- filename: cloudbees-io-component-security-issues-api-openapi.yml
  format: yaml
  label: CloudBees Unify Component Security Issues API
  slug: cloudbees-io-component-security-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-component-security-issues-api-openapi.yml
- filename: cloudbees-io-components-api-openapi.yml
  format: yaml
  label: CloudBees Unify Components API
  slug: cloudbees-io-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-components-api-openapi.yml
- filename: cloudbees-io-edge-runners-api-openapi.yml
  format: yaml
  label: CloudBees Unify Edge runners API
  slug: cloudbees-io-edge-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-edge-runners-api-openapi.yml
- filename: cloudbees-io-environments-api-openapi.yml
  format: yaml
  label: CloudBees Unify Environments API
  slug: cloudbees-io-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-environments-api-openapi.yml
- filename: cloudbees-io-flag-configurations-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flag configurations API
  slug: cloudbees-io-flag-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flag-configurations-api-openapi.yml
- filename: cloudbees-io-flag-custom-properties-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flag custom properties API
  slug: cloudbees-io-flag-custom-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flag-custom-properties-api-openapi.yml
- filename: cloudbees-io-flag-lifecycle-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flag lifecycle API
  slug: cloudbees-io-flag-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flag-lifecycle-api-openapi.yml
- filename: cloudbees-io-flags-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flags API
  slug: cloudbees-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flags-api-openapi.yml
- filename: cloudbees-io-organizations-api-openapi.yml
  format: yaml
  label: CloudBees Unify Organizations API
  slug: cloudbees-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-organizations-api-openapi.yml
- filename: cloudbees-io-runs-api-openapi.yml
  format: yaml
  label: CloudBees Unify Runs API
  slug: cloudbees-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-runs-api-openapi.yml
- filename: cloudbees-io-security-hub-api-openapi.yml
  format: yaml
  label: CloudBees Unify Security Hub API
  slug: cloudbees-io-security-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-security-hub-api-openapi.yml
- filename: cloudbees-io-target-groups-api-openapi.yml
  format: yaml
  label: CloudBees Unify Target groups API
  slug: cloudbees-io-target-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-target-groups-api-openapi.yml
- filename: cloudbees-io-team-memberships-api-openapi.yml
  format: yaml
  label: CloudBees Unify Team Memberships API
  slug: cloudbees-io-team-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-team-memberships-api-openapi.yml
- filename: cloudbees-io-teams-api-openapi.yml
  format: yaml
  label: CloudBees Unify Teams API
  slug: cloudbees-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-teams-api-openapi.yml
- filename: cloudbees-io-users-api-openapi.yml
  format: yaml
  label: CloudBees Unify Users API
  slug: cloudbees-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cloudbees.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: cloudbees.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CloudBees Unify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CloudBees Unify, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: CloudBees Unify
provider_slug: cloudbees-io
slug: cloudbees-io-domain-security
source_filename: cloudbees-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cloudbees.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cloudbees.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudbees-io/security/cloudbees-io-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- CI/CD
- DevOps
- Feature Flags
- Application Security
- MCP
- Software Delivery
- Release Orchestration
---
