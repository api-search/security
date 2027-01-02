---
api_specs:
- filename: openlattice-authorizations-api-openapi.yml
  format: yaml
  label: OpenLattice Authorizations API
  slug: openlattice-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlattice/openapi/openlattice-authorizations-api-openapi.yml
- filename: openlattice-data-api-openapi.yml
  format: yaml
  label: OpenLattice Data API
  slug: openlattice-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlattice/openapi/openlattice-data-api-openapi.yml
- filename: openlattice-edm-api-openapi.yml
  format: yaml
  label: OpenLattice Edm API
  slug: openlattice-edm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlattice/openapi/openlattice-edm-api-openapi.yml
- filename: openlattice-organizations-api-openapi.yml
  format: yaml
  label: OpenLattice Organizations API
  slug: openlattice-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlattice/openapi/openlattice-organizations-api-openapi.yml
- filename: openlattice-permissions-api-openapi.yml
  format: yaml
  label: OpenLattice Permissions API
  slug: openlattice-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlattice/openapi/openlattice-permissions-api-openapi.yml
- filename: openlattice-principal-api-openapi.yml
  format: yaml
  label: OpenLattice Principal API
  slug: openlattice-principal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlattice/openapi/openlattice-principal-api-openapi.yml
- filename: openlattice-search-api-openapi.yml
  format: yaml
  label: OpenLattice Search API
  slug: openlattice-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlattice/openapi/openlattice-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openlattice.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: api.openlattice.com
  https: false
  https_record:
    present: false
- host: api.staging.openlattice.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenLattice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenLattice, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: OpenLattice
provider_slug: openlattice
slug: openlattice-domain-security
source_filename: openlattice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.openlattice.com\n  https_record:\n    present: false\n  https: false\n- host: api.staging.openlattice.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: openlattice.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openlattice/security/openlattice-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Data Integration
- Entity Data Model
- Public Sector
- Analytics
- Graph
- Criminal Justice
---
