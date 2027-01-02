---
api_specs:
- filename: safegrd-dev-certificates-api-openapi.yml
  format: yaml
  label: SafeGrd Certificates API
  slug: safegrd-dev-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-certificates-api-openapi.yml
- filename: safegrd-dev-nodes-api-openapi.yml
  format: yaml
  label: SafeGrd Nodes API
  slug: safegrd-dev-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-nodes-api-openapi.yml
- filename: safegrd-dev-orgs-api-openapi.yml
  format: yaml
  label: SafeGrd Orgs API
  slug: safegrd-dev-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-orgs-api-openapi.yml
- filename: safegrd-dev-plans-api-openapi.yml
  format: yaml
  label: SafeGrd Plans API
  slug: safegrd-dev-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-plans-api-openapi.yml
- filename: safegrd-dev-projects-api-openapi.yml
  format: yaml
  label: SafeGrd Projects API
  slug: safegrd-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-projects-api-openapi.yml
- filename: safegrd-dev-restores-api-openapi.yml
  format: yaml
  label: SafeGrd Restores API
  slug: safegrd-dev-restores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-restores-api-openapi.yml
- filename: safegrd-dev-snapshots-api-openapi.yml
  format: yaml
  label: SafeGrd Snapshots API
  slug: safegrd-dev-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-snapshots-api-openapi.yml
- filename: safegrd-dev-storage-api-openapi.yml
  format: yaml
  label: SafeGrd Storage API
  slug: safegrd-dev-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-storage-api-openapi.yml
- filename: safegrd-dev-summary-api-openapi.yml
  format: yaml
  label: SafeGrd Summary API
  slug: safegrd-dev-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-summary-api-openapi.yml
- filename: safegrd-dev-verifications-api-openapi.yml
  format: yaml
  label: SafeGrd Verifications API
  slug: safegrd-dev-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safegrd-dev/openapi/safegrd-dev-verifications-api-openapi.yml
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
  domain: safegrd.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 12:59:06 2027 GMT
  host: safegrd.dev
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SafeGrd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SafeGrd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SafeGrd
provider_slug: safegrd-dev
slug: safegrd-dev-domain-security
source_filename: safegrd-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: safegrd.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 12:59:06 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: safegrd.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/safegrd-dev/security/safegrd-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Backup
- Database
- Cloud
- Security
- Automation
---
