---
api_specs:
- filename: egnyte-groups-api-openapi.yml
  format: yaml
  label: Egnyte Groups API
  slug: egnyte-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egnyte/openapi/egnyte-groups-api-openapi.yml
- filename: egnyte-links-api-openapi.yml
  format: yaml
  label: Egnyte Links API
  slug: egnyte-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egnyte/openapi/egnyte-links-api-openapi.yml
- filename: egnyte-permissions-api-openapi.yml
  format: yaml
  label: Egnyte Permissions API
  slug: egnyte-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egnyte/openapi/egnyte-permissions-api-openapi.yml
- filename: egnyte-users-api-openapi.yml
  format: yaml
  label: Egnyte Users API
  slug: egnyte-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egnyte/openapi/egnyte-users-api-openapi.yml
- filename: egnyte-filesystem-api-openapi.yml
  format: yaml
  label: Egnyte Filesystem API
  slug: egnyte-filesystem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egnyte/openapi/egnyte-filesystem-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: egnyte.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Mar  6 15:55:24 2027 GMT
  host: www.egnyte.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: developers.egnyte.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Egnyte Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Egnyte, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Egnyte
provider_slug: egnyte
slug: egnyte-domain-security
source_filename: egnyte-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.egnyte.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 15:55:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.egnyte.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: egnyte.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/egnyte/security/egnyte-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- File Sharing
- Content Collaboration
- Enterprise Storage
- Document Management
- Governance
- Data Security
---
