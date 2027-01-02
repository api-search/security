---
api_specs:
- filename: cogram-com-action-items-api-openapi.yml
  format: yaml
  label: Cogram Action Items API
  slug: cogram-com-action-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogram-com/openapi/cogram-com-action-items-api-openapi.yml
- filename: cogram-com-audit-log-api-openapi.yml
  format: yaml
  label: Cogram Audit Log API
  slug: cogram-com-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogram-com/openapi/cogram-com-audit-log-api-openapi.yml
- filename: cogram-com-backup-runs-api-openapi.yml
  format: yaml
  label: Cogram Backup Runs API
  slug: cogram-com-backup-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogram-com/openapi/cogram-com-backup-runs-api-openapi.yml
- filename: cogram-com-board-items-api-openapi.yml
  format: yaml
  label: Cogram Board Items API
  slug: cogram-com-board-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogram-com/openapi/cogram-com-board-items-api-openapi.yml
- filename: cogram-com-data-exports-api-openapi.yml
  format: yaml
  label: Cogram Data Exports API
  slug: cogram-com-data-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogram-com/openapi/cogram-com-data-exports-api-openapi.yml
- filename: cogram-com-directory-api-openapi.yml
  format: yaml
  label: Cogram Directory API
  slug: cogram-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogram-com/openapi/cogram-com-directory-api-openapi.yml
- filename: cogram-com-project-templates-api-openapi.yml
  format: yaml
  label: Cogram Project Templates API
  slug: cogram-com-project-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogram-com/openapi/cogram-com-project-templates-api-openapi.yml
- filename: cogram-com-project-types-api-openapi.yml
  format: yaml
  label: Cogram Project Types API
  slug: cogram-com-project-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogram-com/openapi/cogram-com-project-types-api-openapi.yml
- filename: cogram-com-projects-api-openapi.yml
  format: yaml
  label: Cogram Projects API
  slug: cogram-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogram-com/openapi/cogram-com-projects-api-openapi.yml
- filename: cogram-com-users-api-openapi.yml
  format: yaml
  label: Cogram Users API
  slug: cogram-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogram-com/openapi/cogram-com-users-api-openapi.yml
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
  domain: cogram.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - zoom
hosts:
- cert_expires: Feb 25 15:46:09 2027 GMT
  host: cogram.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 08:24:13 2027 GMT
  host: api.cogram.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cogram Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cogram, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cogram
provider_slug: cogram-com
slug: cogram-com-domain-security
source_filename: cogram-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cogram.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 15:46:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.cogram.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 08:24:13 2027 GMT\n  hsts: null\ndomains:\n- domain: cogram.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - zoom\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cogram-com/security/cogram-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Architecture
- Engineering
- Documentation
- Collaboration
---
