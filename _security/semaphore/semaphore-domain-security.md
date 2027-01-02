---
api_specs:
- filename: semaphore-dashboards-api-openapi.yml
  format: yaml
  label: Semaphore Dashboards API
  slug: semaphore-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semaphore/openapi/semaphore-dashboards-api-openapi.yml
- filename: semaphore-deploymenttargets-api-openapi.yml
  format: yaml
  label: Semaphore DeploymentTargets API
  slug: semaphore-deploymenttargets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semaphore/openapi/semaphore-deploymenttargets-api-openapi.yml
- filename: semaphore-notifications-api-openapi.yml
  format: yaml
  label: Semaphore Notifications API
  slug: semaphore-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semaphore/openapi/semaphore-notifications-api-openapi.yml
- filename: semaphore-pipelines-api-openapi.yml
  format: yaml
  label: Semaphore Pipelines API
  slug: semaphore-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semaphore/openapi/semaphore-pipelines-api-openapi.yml
- filename: semaphore-projects-api-openapi.yml
  format: yaml
  label: Semaphore Projects API
  slug: semaphore-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semaphore/openapi/semaphore-projects-api-openapi.yml
- filename: semaphore-projectsecrets-api-openapi.yml
  format: yaml
  label: Semaphore ProjectSecrets API
  slug: semaphore-projectsecrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semaphore/openapi/semaphore-projectsecrets-api-openapi.yml
- filename: semaphore-secrets-api-openapi.yml
  format: yaml
  label: Semaphore Secrets API
  slug: semaphore-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semaphore/openapi/semaphore-secrets-api-openapi.yml
- filename: semaphore-selfhostedagents-api-openapi.yml
  format: yaml
  label: Semaphore SelfHostedAgents API
  slug: semaphore-selfhostedagents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semaphore/openapi/semaphore-selfhostedagents-api-openapi.yml
- filename: semaphore-selfhostedagenttypes-api-openapi.yml
  format: yaml
  label: Semaphore SelfHostedAgentTypes API
  slug: semaphore-selfhostedagenttypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semaphore/openapi/semaphore-selfhostedagenttypes-api-openapi.yml
- filename: semaphore-tasks-api-openapi.yml
  format: yaml
  label: Semaphore Tasks API
  slug: semaphore-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semaphore/openapi/semaphore-tasks-api-openapi.yml
- filename: semaphore-workflows-api-openapi.yml
  format: yaml
  label: Semaphore Workflows API
  slug: semaphore-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semaphore/openapi/semaphore-workflows-api-openapi.yml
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
  domain: semaphore.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 22:07:42 2027 GMT
  host: semaphore.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Semaphore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Semaphore, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Semaphore
provider_slug: semaphore
slug: semaphore-domain-security
source_filename: semaphore-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: semaphore.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 22:07:42 2027 GMT\n  hsts: false\ndomains:\n- domain: semaphore.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/semaphore/security/semaphore-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- CI/CD
- Continuous Integration
- Continuous Delivery
- Pipelines
- Workflows
- DevOps
- Build Automation
- Software Delivery
- Deployment
- Artifacts
- Developer Tools
---
