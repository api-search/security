---
api_specs:
- filename: plural-agent-api-openapi.yml
  format: yaml
  label: Plural Agent API
  slug: plural-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-agent-api-openapi.yml
- filename: plural-catalog-api-openapi.yml
  format: yaml
  label: Plural Catalog API
  slug: plural-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-catalog-api-openapi.yml
- filename: plural-cluster-api-openapi.yml
  format: yaml
  label: Plural Cluster API
  slug: plural-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-cluster-api-openapi.yml
- filename: plural-cluster-upgrade-api-openapi.yml
  format: yaml
  label: Plural Cluster Upgrade API
  slug: plural-cluster-upgrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-cluster-upgrade-api-openapi.yml
- filename: plural-global-api-openapi.yml
  format: yaml
  label: Plural Global API
  slug: plural-global-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-global-api-openapi.yml
- filename: plural-pipelines-api-openapi.yml
  format: yaml
  label: Plural Pipelines API
  slug: plural-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-pipelines-api-openapi.yml
- filename: plural-prautomation-api-openapi.yml
  format: yaml
  label: Plural Prautomation API
  slug: plural-prautomation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-prautomation-api-openapi.yml
- filename: plural-projects-api-openapi.yml
  format: yaml
  label: Plural Projects API
  slug: plural-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-projects-api-openapi.yml
- filename: plural-pullrequest-api-openapi.yml
  format: yaml
  label: Plural Pullrequest API
  slug: plural-pullrequest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-pullrequest-api-openapi.yml
- filename: plural-repos-api-openapi.yml
  format: yaml
  label: Plural Repos API
  slug: plural-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-repos-api-openapi.yml
- filename: plural-scm-api-openapi.yml
  format: yaml
  label: Plural Scm API
  slug: plural-scm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-scm-api-openapi.yml
- filename: plural-sentinel-api-openapi.yml
  format: yaml
  label: Plural Sentinel API
  slug: plural-sentinel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-sentinel-api-openapi.yml
- filename: plural-service-accounts-api-openapi.yml
  format: yaml
  label: Plural Service Accounts API
  slug: plural-service-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-service-accounts-api-openapi.yml
- filename: plural-service-api-openapi.yml
  format: yaml
  label: Plural Service API
  slug: plural-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-service-api-openapi.yml
- filename: plural-stacks-api-openapi.yml
  format: yaml
  label: Plural Stacks API
  slug: plural-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-stacks-api-openapi.yml
- filename: plural-user-api-openapi.yml
  format: yaml
  label: Plural User API
  slug: plural-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-user-api-openapi.yml
- filename: plural-workbench-api-openapi.yml
  format: yaml
  label: Plural Workbench API
  slug: plural-workbench-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plural/openapi/plural-workbench-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plural.sh
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: www.plural.sh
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
name: Plural Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plural, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Plural
provider_slug: plural
slug: plural-domain-security
source_filename: plural-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.plural.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: plural.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plural/security/plural-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Kubernetes
- DevOps
- Infrastructure as Code
- Continuous Deployment
- GitOps
- Platform Engineering
- AI Agents
- Fleet Management
---
