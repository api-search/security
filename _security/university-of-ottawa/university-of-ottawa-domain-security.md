---
api_specs:
- filename: university-of-ottawa-authn-api-openapi.yml
  format: yaml
  label: University of Ottawa Authn API
  slug: university-of-ottawa-authn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-ottawa/openapi/university-of-ottawa-authn-api-openapi.yml
- filename: university-of-ottawa-core-api-openapi.yml
  format: yaml
  label: University of Ottawa Core API
  slug: university-of-ottawa-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-ottawa/openapi/university-of-ottawa-core-api-openapi.yml
- filename: university-of-ottawa-discover-api-openapi.yml
  format: yaml
  label: University of Ottawa Discover API
  slug: university-of-ottawa-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-ottawa/openapi/university-of-ottawa-discover-api-openapi.yml
- filename: university-of-ottawa-node-api-openapi.yml
  format: yaml
  label: University of Ottawa Node API
  slug: university-of-ottawa-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-ottawa/openapi/university-of-ottawa-node-api-openapi.yml
- filename: university-of-ottawa-request-api-openapi.yml
  format: yaml
  label: University of Ottawa Request API
  slug: university-of-ottawa-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-ottawa/openapi/university-of-ottawa-request-api-openapi.yml
- filename: university-of-ottawa-taxonomy-term-api-openapi.yml
  format: yaml
  label: University of Ottawa Taxonomy Term API
  slug: university-of-ottawa-taxonomy-term-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-ottawa/openapi/university-of-ottawa-taxonomy-term-api-openapi.yml
- filename: university-of-ottawa-uo-research-recherche-uo-research-dspace-rest-api-api-openapi.yml
  format: yaml
  label: University of Ottawa UO Research (Recherche UO Research) DSpace REST API
  slug: university-of-ottawa-uo-research-recherche-uo-research-dspace-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-ottawa/openapi/university-of-ottawa-uo-research-recherche-uo-research-dspace-rest-api-api-openapi.yml
- filename: university-of-ottawa-uottawa-ca-content-json-api-api-openapi.yml
  format: yaml
  label: University of Ottawa Uottawa.ca Content JSON:API API
  slug: university-of-ottawa-uottawa-ca-content-json-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-ottawa/openapi/university-of-ottawa-uottawa-ca-content-json-api-api-openapi.yml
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
  domain: uottawa.ca
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Feb  5 13:15:47 2027 GMT
  host: www.uottawa.ca
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: it.uottawa.ca
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: fca-caf.uottawa.ca
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Ottawa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Ottawa, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Ottawa
provider_slug: university-of-ottawa
slug: university-of-ottawa-domain-security
source_filename: university-of-ottawa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uottawa.ca\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 13:15:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: it.uottawa.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: fca-caf.uottawa.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: uottawa.ca\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-ottawa/security/university-of-ottawa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Canada
- Ontario
- Public Research University
- U15
- Institutional Repository
- Research Data
- Library
- Course Catalog
- Identity Federation
- Shibboleth
- SAML
- DSpace
- OAI-PMH
- JSON:API
- Open Access
- DataCite
- Crossref
- ROR
---
