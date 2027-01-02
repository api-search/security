---
api_specs:
- filename: cloudbees-computer-api-openapi.yml
  format: yaml
  label: CloudBees Computer API
  slug: cloudbees-computer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-computer-api-openapi.yml
- filename: cloudbees-createitem-api-openapi.yml
  format: yaml
  label: CloudBees CreateItem API
  slug: cloudbees-createitem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-createitem-api-openapi.yml
- filename: cloudbees-job-api-openapi.yml
  format: yaml
  label: CloudBees Job API
  slug: cloudbees-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-job-api-openapi.yml
- filename: cloudbees-json-api-openapi.yml
  format: yaml
  label: CloudBees Json API
  slug: cloudbees-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-json-api-openapi.yml
- filename: cloudbees-python-api-openapi.yml
  format: yaml
  label: CloudBees Python API
  slug: cloudbees-python-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-python-api-openapi.yml
- filename: cloudbees-queue-api-openapi.yml
  format: yaml
  label: CloudBees Queue API
  slug: cloudbees-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-queue-api-openapi.yml
- filename: cloudbees-xml-api-openapi.yml
  format: yaml
  label: CloudBees Xml API
  slug: cloudbees-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-xml-api-openapi.yml
- filename: cloudbees-components-api-openapi.yml
  format: yaml
  label: CloudBees Components API
  slug: cloudbees-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-components-api-openapi.yml
- filename: cloudbees-environments-api-openapi.yml
  format: yaml
  label: CloudBees Environments API
  slug: cloudbees-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-environments-api-openapi.yml
- filename: cloudbees-flag-configurations-api-openapi.yml
  format: yaml
  label: CloudBees Flag configurations API
  slug: cloudbees-flag-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-flag-configurations-api-openapi.yml
- filename: cloudbees-flag-custom-properties-api-openapi.yml
  format: yaml
  label: CloudBees Flag custom properties API
  slug: cloudbees-flag-custom-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-flag-custom-properties-api-openapi.yml
- filename: cloudbees-flag-lifecycle-api-openapi.yml
  format: yaml
  label: CloudBees Flag lifecycle API
  slug: cloudbees-flag-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-flag-lifecycle-api-openapi.yml
- filename: cloudbees-flags-api-openapi.yml
  format: yaml
  label: CloudBees Flags API
  slug: cloudbees-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-flags-api-openapi.yml
- filename: cloudbees-organizations-api-openapi.yml
  format: yaml
  label: CloudBees Organizations API
  slug: cloudbees-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-organizations-api-openapi.yml
- filename: cloudbees-runs-api-openapi.yml
  format: yaml
  label: CloudBees Runs API
  slug: cloudbees-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-runs-api-openapi.yml
- filename: cloudbees-target-groups-api-openapi.yml
  format: yaml
  label: CloudBees Target groups API
  slug: cloudbees-target-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-target-groups-api-openapi.yml
- filename: cloudbees-teams-api-openapi.yml
  format: yaml
  label: CloudBees Teams API
  slug: cloudbees-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-teams-api-openapi.yml
- filename: cloudbees-users-api-openapi.yml
  format: yaml
  label: CloudBees Users API
  slug: cloudbees-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-users-api-openapi.yml
- filename: cloudbees-edge-runners-api-openapi.yml
  format: yaml
  label: CloudBees Edge runners API
  slug: cloudbees-edge-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees/openapi/cloudbees-edge-runners-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issuewild "rapidssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cloudbees.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - stripe
  - twilio
hosts:
- cert_expires: Mar  1 23:48:57 2027 GMT
  host: www.cloudbees.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 11:28:29 2027 GMT
  host: docs.cloudbees.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: example.cloudbees.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CloudBees Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CloudBees, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CloudBees
provider_slug: cloudbees
slug: cloudbees-domain-security
source_filename: cloudbees-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloudbees.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:48:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cloudbees.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:28:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: example.cloudbees.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cloudbees.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"rapidssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n\
  \  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudbees/security/cloudbees-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CI/CD
- Continuous Delivery
- Continuous Integration
- Developer Tools
- DevOps
- Feature Flags
- Feature Management
- Jenkins
- Release Orchestration
- Software Delivery
---
