---
api_specs:
- filename: sirion-contract-requests-api-openapi.yml
  format: yaml
  label: Sirion Contract Requests API
  slug: sirion-contract-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sirion/openapi/sirion-contract-requests-api-openapi.yml
- filename: sirion-contracts-api-openapi.yml
  format: yaml
  label: Sirion Contracts API
  slug: sirion-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sirion/openapi/sirion-contracts-api-openapi.yml
- filename: sirion-metadata-clauses-api-openapi.yml
  format: yaml
  label: Sirion Metadata & Clauses API
  slug: sirion-metadata-clauses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sirion/openapi/sirion-metadata-clauses-api-openapi.yml
- filename: sirion-obligations-api-openapi.yml
  format: yaml
  label: Sirion Obligations API
  slug: sirion-obligations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sirion/openapi/sirion-obligations-api-openapi.yml
- filename: sirion-suppliers-api-openapi.yml
  format: yaml
  label: Sirion Suppliers API
  slug: sirion-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sirion/openapi/sirion-suppliers-api-openapi.yml
- filename: sirion-webhooks-api-openapi.yml
  format: yaml
  label: Sirion Webhooks API
  slug: sirion-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sirion/openapi/sirion-webhooks-api-openapi.yml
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
  domain: sirion.ai
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 15 04:38:58 2027 GMT
  host: www.sirion.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sirion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sirion, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sirion
provider_slug: sirion
slug: sirion-domain-security
source_filename: sirion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sirion.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 04:38:58 2027 GMT\n  hsts: null\ndomains:\n- domain: sirion.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sirion/security/sirion-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Contract Management
- Contract Lifecycle Management
- Contracts
- Artificial Intelligence
- Enterprise
- Legal
- Agreements
- Supplier Management
- Obligations
---
