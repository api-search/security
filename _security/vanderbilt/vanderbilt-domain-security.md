---
api_specs:
- filename: vanderbilt-broadcasts-api-openapi.yml
  format: yaml
  label: Vanderbilt University Broadcasts API
  slug: vanderbilt-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanderbilt/openapi/vanderbilt-broadcasts-api-openapi.yml
- filename: vanderbilt-metadata-api-openapi.yml
  format: yaml
  label: Vanderbilt University Metadata API
  slug: vanderbilt-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanderbilt/openapi/vanderbilt-metadata-api-openapi.yml
- filename: vanderbilt-search-api-openapi.yml
  format: yaml
  label: Vanderbilt University Search API
  slug: vanderbilt-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanderbilt/openapi/vanderbilt-search-api-openapi.yml
- filename: vanderbilt-service-api-openapi.yml
  format: yaml
  label: Vanderbilt University Service API
  slug: vanderbilt-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanderbilt/openapi/vanderbilt-service-api-openapi.yml
- filename: vanderbilt-sparql-api-openapi.yml
  format: yaml
  label: Vanderbilt University SPARQL API
  slug: vanderbilt-sparql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanderbilt/openapi/vanderbilt-sparql-api-openapi.yml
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
  domain: vanderbilt.edu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.vanderbilt.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: ir.vanderbilt.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: irbe.library.vanderbilt.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vanderbilt University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vanderbilt University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vanderbilt University
provider_slug: vanderbilt
slug: vanderbilt-domain-security
source_filename: vanderbilt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vanderbilt.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: false\n- host: ir.vanderbilt.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: false\n- host: irbe.library.vanderbilt.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: vanderbilt.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vanderbilt/security/vanderbilt-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- University
- Higher Education
- Education
- Private Research University
- Research Data
- Institutional Repository
- Linked Data
- SPARQL
- Digital Collections
- Television News Archive
- Identity Federation
- Library
- Nashville
- Tennessee
- United States
---
