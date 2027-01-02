---
api_specs:
- filename: octopus-deploy-accounts-api-openapi.yml
  format: yaml
  label: Octopus Deploy Accounts API
  slug: octopus-deploy-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopus-deploy/openapi/octopus-deploy-accounts-api-openapi.yml
- filename: octopus-deploy-environments-api-openapi.yml
  format: yaml
  label: Octopus Deploy Environments API
  slug: octopus-deploy-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopus-deploy/openapi/octopus-deploy-environments-api-openapi.yml
- filename: octopus-deploy-feeds-api-openapi.yml
  format: yaml
  label: Octopus Deploy Feeds API
  slug: octopus-deploy-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopus-deploy/openapi/octopus-deploy-feeds-api-openapi.yml
- filename: octopus-deploy-machines-api-openapi.yml
  format: yaml
  label: Octopus Deploy Machines API
  slug: octopus-deploy-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopus-deploy/openapi/octopus-deploy-machines-api-openapi.yml
- filename: octopus-deploy-projects-api-openapi.yml
  format: yaml
  label: Octopus Deploy Projects API
  slug: octopus-deploy-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopus-deploy/openapi/octopus-deploy-projects-api-openapi.yml
- filename: octopus-deploy-root-api-openapi.yml
  format: yaml
  label: Octopus Deploy Root API
  slug: octopus-deploy-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopus-deploy/openapi/octopus-deploy-root-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: octopus.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - miro
  - openai
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: your-octopus.example
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 23 23:59:59 2027 GMT
  host: octopus.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: your-octopus.example
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Octopus Deploy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Octopus Deploy, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Octopus Deploy
provider_slug: octopus-deploy
slug: octopus-deploy-domain-security
source_filename: octopus-deploy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: octopus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: your-octopus.example\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: octopus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: your-octopus.example\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/octopus-deploy/security/octopus-deploy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DevOps
- Continuous Delivery
- Deployment Automation
- Release Management
- Runbooks
- CI/CD
- Developer Tools
- Australia
---
