---
api_specs:
- filename: boldo-io-access-domains-api-openapi.yml
  format: yaml
  label: Boldo Access Domains API
  slug: boldo-io-access-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-access-domains-api-openapi.yml
- filename: boldo-io-analytics-api-openapi.yml
  format: yaml
  label: Boldo Analytics API
  slug: boldo-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-analytics-api-openapi.yml
- filename: boldo-io-api-keys-api-openapi.yml
  format: yaml
  label: Boldo API Keys API
  slug: boldo-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-api-keys-api-openapi.yml
- filename: boldo-io-assets-api-openapi.yml
  format: yaml
  label: Boldo Assets API
  slug: boldo-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-assets-api-openapi.yml
- filename: boldo-io-bulk-operations-api-openapi.yml
  format: yaml
  label: Boldo Bulk Operations API
  slug: boldo-io-bulk-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-bulk-operations-api-openapi.yml
- filename: boldo-io-meta-api-openapi.yml
  format: yaml
  label: Boldo Meta API
  slug: boldo-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-meta-api-openapi.yml
- filename: boldo-io-metamodel-api-openapi.yml
  format: yaml
  label: Boldo Metamodel API
  slug: boldo-io-metamodel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-metamodel-api-openapi.yml
- filename: boldo-io-relationships-api-openapi.yml
  format: yaml
  label: Boldo Relationships API
  slug: boldo-io-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-relationships-api-openapi.yml
- filename: boldo-io-roles-api-openapi.yml
  format: yaml
  label: Boldo Roles API
  slug: boldo-io-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-roles-api-openapi.yml
- filename: boldo-io-scenarios-api-openapi.yml
  format: yaml
  label: Boldo Scenarios API
  slug: boldo-io-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-scenarios-api-openapi.yml
- filename: boldo-io-users-api-openapi.yml
  format: yaml
  label: Boldo Users API
  slug: boldo-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: boldo.io
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jan 25 23:42:02 2027 GMT
  host: boldo.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Boldo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boldo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Boldo
provider_slug: boldo-io
slug: boldo-io-domain-security
source_filename: boldo-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boldo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 23:42:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: boldo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boldo-io/security/boldo-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Enterprise Architecture
- IT Mapping
- Application Portfolio Management
- CMDB
- MCP
- Software-as-a-Service
- France
---
