---
api_specs:
- filename: artifactory-aql-search-api-openapi.yml
  format: yaml
  label: JFrog Artifactory AQL Search API
  slug: artifactory-aql-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-aql-search-api-openapi.yml
- filename: artifactory-artifactory-extensions-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Extensions API
  slug: artifactory-artifactory-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-artifactory-extensions-api-openapi.yml
- filename: artifactory-artifacts-storage-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Artifacts & Storage API
  slug: artifactory-artifacts-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-artifacts-storage-api-openapi.yml
- filename: artifactory-base-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Base API
  slug: artifactory-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-base-api-openapi.yml
- filename: artifactory-blobs-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Blobs API
  slug: artifactory-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-blobs-api-openapi.yml
- filename: artifactory-build-diff-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Build Diff API
  slug: artifactory-build-diff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-build-diff-api-openapi.yml
- filename: artifactory-build-info-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Build Info API
  slug: artifactory-build-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-build-info-api-openapi.yml
- filename: artifactory-build-management-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Build Management API
  slug: artifactory-build-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-build-management-api-openapi.yml
- filename: artifactory-build-promotion-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Build Promotion API
  slug: artifactory-build-promotion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-build-promotion-api-openapi.yml
- filename: artifactory-catalog-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Catalog API
  slug: artifactory-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-catalog-api-openapi.yml
- filename: artifactory-manifests-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Manifests API
  slug: artifactory-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-manifests-api-openapi.yml
- filename: artifactory-replication-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Replication API
  slug: artifactory-replication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-replication-api-openapi.yml
- filename: artifactory-repositories-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Repositories API
  slug: artifactory-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-repositories-api-openapi.yml
- filename: artifactory-search-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Search API
  slug: artifactory-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-search-api-openapi.yml
- filename: artifactory-security-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Security API
  slug: artifactory-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-security-api-openapi.yml
- filename: artifactory-system-configuration-api-openapi.yml
  format: yaml
  label: JFrog Artifactory System & Configuration API
  slug: artifactory-system-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-system-configuration-api-openapi.yml
- filename: artifactory-tags-api-openapi.yml
  format: yaml
  label: JFrog Artifactory Tags API
  slug: artifactory-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifactory/openapi/artifactory-tags-api-openapi.yml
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
  domain: jfrog.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - miro
  - postman
  - slack
  - stripe
hosts:
- cert_expires: Jun 22 09:41:47 2027 GMT
  host: www.jfrog.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 22 09:41:47 2027 GMT
  host: jfrog.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: JFrog Artifactory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JFrog Artifactory, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: JFrog Artifactory
provider_slug: artifactory
slug: artifactory-domain-security
source_filename: artifactory-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jfrog.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 09:41:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: jfrog.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 09:41:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jfrog.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - miro\n  - postman\n  - slack\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/artifactory/security/artifactory-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artifacts
- DevOps
- CI/CD
- Docker Registry
- Maven
- Package Management
- Repository
---
