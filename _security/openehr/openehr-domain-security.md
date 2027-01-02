---
api_specs:
- filename: openehr-adl1-4-api-openapi.yml
  format: yaml
  label: openEHR ADL1.4 API
  slug: openehr-adl1-4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-adl1-4-api-openapi.yml
- filename: openehr-adl2-api-openapi.yml
  format: yaml
  label: openEHR ADL2 API
  slug: openehr-adl2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-adl2-api-openapi.yml
- filename: openehr-agent-api-openapi.yml
  format: yaml
  label: openEHR AGENT API
  slug: openehr-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-agent-api-openapi.yml
- filename: openehr-composition-api-openapi.yml
  format: yaml
  label: openEHR COMPOSITION API
  slug: openehr-composition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-composition-api-openapi.yml
- filename: openehr-contribution-api-openapi.yml
  format: yaml
  label: openEHR CONTRIBUTION API
  slug: openehr-contribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-contribution-api-openapi.yml
- filename: openehr-directory-api-openapi.yml
  format: yaml
  label: openEHR DIRECTORY API
  slug: openehr-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-directory-api-openapi.yml
- filename: openehr-ehr-api-openapi.yml
  format: yaml
  label: openEHR EHR API
  slug: openehr-ehr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-ehr-api-openapi.yml
- filename: openehr-ehr-status-api-openapi.yml
  format: yaml
  label: openEHR EHR STATUS API
  slug: openehr-ehr-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-ehr-status-api-openapi.yml
- filename: openehr-group-api-openapi.yml
  format: yaml
  label: openEHR GROUP API
  slug: openehr-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-group-api-openapi.yml
- filename: openehr-item-tag-api-openapi.yml
  format: yaml
  label: openEHR ITEM TAG API
  slug: openehr-item-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-item-tag-api-openapi.yml
- filename: openehr-options-api-openapi.yml
  format: yaml
  label: openEHR Options API
  slug: openehr-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-options-api-openapi.yml
- filename: openehr-organisation-api-openapi.yml
  format: yaml
  label: openEHR ORGANISATION API
  slug: openehr-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-organisation-api-openapi.yml
- filename: openehr-person-api-openapi.yml
  format: yaml
  label: openEHR PERSON API
  slug: openehr-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-person-api-openapi.yml
- filename: openehr-query-api-openapi.yml
  format: yaml
  label: openEHR Query API
  slug: openehr-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-query-api-openapi.yml
- filename: openehr-role-api-openapi.yml
  format: yaml
  label: openEHR ROLE API
  slug: openehr-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-role-api-openapi.yml
- filename: openehr-versioned-party-api-openapi.yml
  format: yaml
  label: openEHR VERSIONED PARTY API
  slug: openehr-versioned-party-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openehr/openapi/openehr-versioned-party-api-openapi.yml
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
  domain: openehr.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 11 02:14:21 2027 GMT
  host: openehr.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 09:54:20 2027 GMT
  host: specifications.openehr.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: openEHR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for openEHR, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: openEHR
provider_slug: openehr
slug: openehr-domain-security
source_filename: openehr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openehr.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 02:14:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: specifications.openehr.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 09:54:20 2027 GMT\n  hsts: false\ndomains:\n- domain: openehr.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openehr/security/openehr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- openEHR
- Healthcare
- Electronic Health Records
- Health Informatics
- Standards
- Specification
- Interoperability
- Information Model
- Archetypes
- AQL
- ADL
- Clinical Modelling
- Reference Model
- Not-for-profit
---
