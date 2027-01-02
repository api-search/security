---
api_specs:
- filename: vers-commit-tags-api-openapi.yml
  format: yaml
  label: Vers Commit Tags API
  slug: vers-commit-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-commit-tags-api-openapi.yml
- filename: vers-commits-api-openapi.yml
  format: yaml
  label: Vers Commits API
  slug: vers-commits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-commits-api-openapi.yml
- filename: vers-deploy-api-openapi.yml
  format: yaml
  label: Vers Deploy API
  slug: vers-deploy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-deploy-api-openapi.yml
- filename: vers-domains-api-openapi.yml
  format: yaml
  label: Vers Domains API
  slug: vers-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-domains-api-openapi.yml
- filename: vers-env-vars-api-openapi.yml
  format: yaml
  label: Vers Env Vars API
  slug: vers-env-vars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-env-vars-api-openapi.yml
- filename: vers-images-api-openapi.yml
  format: yaml
  label: Vers Images API
  slug: vers-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-images-api-openapi.yml
- filename: vers-keys-api-openapi.yml
  format: yaml
  label: Vers Keys API
  slug: vers-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-keys-api-openapi.yml
- filename: vers-public-repositories-api-openapi.yml
  format: yaml
  label: Vers Public Repositories API
  slug: vers-public-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-public-repositories-api-openapi.yml
- filename: vers-repositories-api-openapi.yml
  format: yaml
  label: Vers Repositories API
  slug: vers-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-repositories-api-openapi.yml
- filename: vers-system-api-openapi.yml
  format: yaml
  label: Vers System API
  slug: vers-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-system-api-openapi.yml
- filename: vers-vm-api-openapi.yml
  format: yaml
  label: Vers Vm API
  slug: vers-vm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-vm-api-openapi.yml
- filename: vers-vms-api-openapi.yml
  format: yaml
  label: Vers Vms API
  slug: vers-vms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vers/openapi/vers-vms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vers.sh
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 15 15:45:52 2027 GMT
  host: vers.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 20:10:56 2027 GMT
  host: docs.vers.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 03:05:45 2027 GMT
  host: api.vers.sh
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vers, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vers
provider_slug: vers
slug: vers-domain-security
source_filename: vers-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vers.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 15:45:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.vers.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 20:10:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.vers.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 03:05:45 2027 GMT\n  hsts: false\ndomains:\n- domain: vers.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vers/security/vers-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Compute
- Virtualization
- MicroVM
- Orchestration
- Infrastructure
- AI Agents
- Developer Tools
- Sandbox
- CI/CD
---
