---
api_specs:
- filename: physna-collections-api-openapi.yml
  format: yaml
  label: Physna Collections API
  slug: physna-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/physna/openapi/physna-collections-api-openapi.yml
- filename: physna-deprecated-api-openapi.yml
  format: yaml
  label: Physna Deprecated API
  slug: physna-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/physna/openapi/physna-deprecated-api-openapi.yml
- filename: physna-folders-api-openapi.yml
  format: yaml
  label: Physna Folders API
  slug: physna-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/physna/openapi/physna-folders-api-openapi.yml
- filename: physna-image-search-api-openapi.yml
  format: yaml
  label: Physna Image Search API
  slug: physna-image-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/physna/openapi/physna-image-search-api-openapi.yml
- filename: physna-metadata-api-openapi.yml
  format: yaml
  label: Physna Metadata API
  slug: physna-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/physna/openapi/physna-metadata-api-openapi.yml
- filename: physna-models-api-openapi.yml
  format: yaml
  label: Physna Models API
  slug: physna-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/physna/openapi/physna-models-api-openapi.yml
- filename: physna-users-api-openapi.yml
  format: yaml
  label: Physna Users API
  slug: physna-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/physna/openapi/physna-users-api-openapi.yml
- filename: physna-client-credentials-api-openapi.yml
  format: yaml
  label: Physna Client Credentials API
  slug: physna-client-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/physna/openapi/physna-client-credentials-api-openapi.yml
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
  domain: physna.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 22 00:50:31 2027 GMT
  host: www.physna.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 03:15:00 2027 GMT
  host: api.physna.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Physna Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Physna, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Physna
provider_slug: physna
slug: physna-domain-security
source_filename: physna-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.physna.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 00:50:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.physna.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 03:15:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: physna.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/physna/security/physna-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- 3D
- Geometric Search
- Manufacturing
- Engineering
- Machine Learning
- Search
- Computer Vision
- Product Development
---
