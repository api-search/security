---
api_specs:
- filename: stanford-about-api-openapi.yml
  format: yaml
  label: Stanford University About API
  slug: stanford-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-about-api-openapi.yml
- filename: stanford-authentication-api-openapi.yml
  format: yaml
  label: Stanford University Authentication API
  slug: stanford-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-authentication-api-openapi.yml
- filename: stanford-catalog-api-openapi.yml
  format: yaml
  label: Stanford University Catalog API
  slug: stanford-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-catalog-api-openapi.yml
- filename: stanford-events-api-openapi.yml
  format: yaml
  label: Stanford University Events API
  slug: stanford-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-events-api-openapi.yml
- filename: stanford-files-api-openapi.yml
  format: yaml
  label: Stanford University Files API
  slug: stanford-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-files-api-openapi.yml
- filename: stanford-identifiers-api-openapi.yml
  format: yaml
  label: Stanford University Identifiers API
  slug: stanford-identifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-identifiers-api-openapi.yml
- filename: stanford-integrations-api-openapi.yml
  format: yaml
  label: Stanford University Integrations API
  slug: stanford-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-integrations-api-openapi.yml
- filename: stanford-jobs-api-openapi.yml
  format: yaml
  label: Stanford University Jobs API
  slug: stanford-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-jobs-api-openapi.yml
- filename: stanford-legacy-api-openapi.yml
  format: yaml
  label: Stanford University Legacy API
  slug: stanford-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-legacy-api-openapi.yml
- filename: stanford-metadata-api-openapi.yml
  format: yaml
  label: Stanford University Metadata API
  slug: stanford-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-metadata-api-openapi.yml
- filename: stanford-objects-api-openapi.yml
  format: yaml
  label: Stanford University Objects API
  slug: stanford-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-objects-api-openapi.yml
- filename: stanford-release-tags-api-openapi.yml
  format: yaml
  label: Stanford University Release Tags API
  slug: stanford-release-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-release-tags-api-openapi.yml
- filename: stanford-tags-api-openapi.yml
  format: yaml
  label: Stanford University Tags API
  slug: stanford-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-tags-api-openapi.yml
- filename: stanford-versions-api-openapi.yml
  format: yaml
  label: Stanford University Versions API
  slug: stanford-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-versions-api-openapi.yml
- filename: stanford-workflows-api-openapi.yml
  format: yaml
  label: Stanford University Workflows API
  slug: stanford-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-workflows-api-openapi.yml
- filename: stanford-workspaces-api-openapi.yml
  format: yaml
  label: Stanford University Workspaces API
  slug: stanford-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanford/openapi/stanford-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: stanford.edu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - google
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Jan 21 12:33:42 2027 GMT
  host: www.stanford.edu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 09:13:42 2027 GMT
  host: api.library.stanford.edu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 30 18:46:50 2027 GMT
  host: purl.stanford.edu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Stanford University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stanford University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Stanford University
provider_slug: stanford
slug: stanford-domain-security
source_filename: stanford-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stanford.edu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 12:33:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.library.stanford.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 09:13:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: purl.stanford.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 30 18:46:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stanford.edu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - google\n  - notion\n  - openai\n  - stripe\n  mx:\
  \ 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stanford/security/stanford-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Research
- United States
- California
- Private Research University
- Association of American Universities
- Research Repository
- Course Catalog
- Identity Federation
- Library
- Digital Repository
- Artificial Intelligence
- IIIF
---
