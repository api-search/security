---
api_specs:
- filename: lakefs-actions-api-openapi.yml
  format: yaml
  label: lakeFS Actions API
  slug: lakefs-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-actions-api-openapi.yml
- filename: lakefs-auth-api-openapi.yml
  format: yaml
  label: lakeFS Auth API
  slug: lakefs-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-auth-api-openapi.yml
- filename: lakefs-branches-api-openapi.yml
  format: yaml
  label: lakeFS Branches API
  slug: lakefs-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-branches-api-openapi.yml
- filename: lakefs-commits-api-openapi.yml
  format: yaml
  label: lakeFS Commits API
  slug: lakefs-commits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-commits-api-openapi.yml
- filename: lakefs-config-api-openapi.yml
  format: yaml
  label: lakeFS Config API
  slug: lakefs-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-config-api-openapi.yml
- filename: lakefs-experimental-api-openapi.yml
  format: yaml
  label: lakeFS Experimental API
  slug: lakefs-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-experimental-api-openapi.yml
- filename: lakefs-external-api-openapi.yml
  format: yaml
  label: lakeFS External API
  slug: lakefs-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-external-api-openapi.yml
- filename: lakefs-import-api-openapi.yml
  format: yaml
  label: lakeFS Import API
  slug: lakefs-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-import-api-openapi.yml
- filename: lakefs-internal-api-openapi.yml
  format: yaml
  label: lakeFS Internal API
  slug: lakefs-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-internal-api-openapi.yml
- filename: lakefs-metadata-api-openapi.yml
  format: yaml
  label: lakeFS Metadata API
  slug: lakefs-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-metadata-api-openapi.yml
- filename: lakefs-objects-api-openapi.yml
  format: yaml
  label: lakeFS Objects API
  slug: lakefs-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-objects-api-openapi.yml
- filename: lakefs-pulls-api-openapi.yml
  format: yaml
  label: lakeFS Pulls API
  slug: lakefs-pulls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-pulls-api-openapi.yml
- filename: lakefs-refs-api-openapi.yml
  format: yaml
  label: lakeFS Refs API
  slug: lakefs-refs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-refs-api-openapi.yml
- filename: lakefs-repositories-api-openapi.yml
  format: yaml
  label: lakeFS Repositories API
  slug: lakefs-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-repositories-api-openapi.yml
- filename: lakefs-staging-api-openapi.yml
  format: yaml
  label: lakeFS Staging API
  slug: lakefs-staging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-staging-api-openapi.yml
- filename: lakefs-tags-api-openapi.yml
  format: yaml
  label: lakeFS Tags API
  slug: lakefs-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-tags-api-openapi.yml
- filename: lakefs-health-check-api-openapi.yml
  format: yaml
  label: lakeFS Health Check API
  slug: lakefs-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lakefs/openapi/lakefs-health-check-api-openapi.yml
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
  domain: lakefs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 03:40:47 2027 GMT
  host: lakefs.io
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
name: lakeFS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lakeFS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: lakeFS
provider_slug: lakefs
slug: lakefs-domain-security
source_filename: lakefs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lakefs.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:40:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lakefs.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lakefs/security/lakefs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Version Control
- Data Lake
- Git-like
- Open Source
---
