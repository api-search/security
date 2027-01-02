---
api_specs:
- filename: omnirx-org-assistance-api-openapi.yml
  format: yaml
  label: OmniRx Assistance API
  slug: omnirx-org-assistance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnirx-org/openapi/omnirx-org-assistance-api-openapi.yml
- filename: omnirx-org-changes-api-openapi.yml
  format: yaml
  label: OmniRx Changes API
  slug: omnirx-org-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnirx-org/openapi/omnirx-org-changes-api-openapi.yml
- filename: omnirx-org-conditions-api-openapi.yml
  format: yaml
  label: OmniRx Conditions API
  slug: omnirx-org-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnirx-org/openapi/omnirx-org-conditions-api-openapi.yml
- filename: omnirx-org-dossier-api-openapi.yml
  format: yaml
  label: OmniRx Dossier API
  slug: omnirx-org-dossier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnirx-org/openapi/omnirx-org-dossier-api-openapi.yml
- filename: omnirx-org-drugs-api-openapi.yml
  format: yaml
  label: OmniRx Drugs API
  slug: omnirx-org-drugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnirx-org/openapi/omnirx-org-drugs-api-openapi.yml
- filename: omnirx-org-fact-api-openapi.yml
  format: yaml
  label: OmniRx Fact API
  slug: omnirx-org-fact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnirx-org/openapi/omnirx-org-fact-api-openapi.yml
- filename: omnirx-org-findings-api-openapi.yml
  format: yaml
  label: OmniRx Findings API
  slug: omnirx-org-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnirx-org/openapi/omnirx-org-findings-api-openapi.yml
- filename: omnirx-org-index-json-api-openapi.yml
  format: yaml
  label: OmniRx Index.json API
  slug: omnirx-org-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnirx-org/openapi/omnirx-org-index-json-api-openapi.yml
- filename: omnirx-org-offers-api-openapi.yml
  format: yaml
  label: OmniRx Offers API
  slug: omnirx-org-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnirx-org/openapi/omnirx-org-offers-api-openapi.yml
- filename: omnirx-org-states-api-openapi.yml
  format: yaml
  label: OmniRx States API
  slug: omnirx-org-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnirx-org/openapi/omnirx-org-states-api-openapi.yml
- filename: omnirx-org-termination-api-openapi.yml
  format: yaml
  label: OmniRx Termination API
  slug: omnirx-org-termination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omnirx-org/openapi/omnirx-org-termination-api-openapi.yml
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
  domain: omnirx.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 22:10:06 2027 GMT
  host: omnirx.org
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OmniRx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OmniRx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: OmniRx
provider_slug: omnirx-org
slug: omnirx-org-domain-security
source_filename: omnirx-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: omnirx.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 22:10:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: omnirx.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/omnirx-org/security/omnirx-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Healthcare
- Pharmacy
- Drug Interactions
- Patient Assistance
- Formulary
- Open Data
- Static API
---
