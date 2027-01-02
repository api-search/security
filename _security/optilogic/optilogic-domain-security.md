---
api_specs:
- filename: optilogic-authentication-api-openapi.yml
  format: yaml
  label: Optilogic Authentication API
  slug: optilogic-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optilogic/openapi/optilogic-authentication-api-openapi.yml
- filename: optilogic-job-api-openapi.yml
  format: yaml
  label: Optilogic Job API
  slug: optilogic-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optilogic/openapi/optilogic-job-api-openapi.yml
- filename: optilogic-storage-api-openapi.yml
  format: yaml
  label: Optilogic Storage API
  slug: optilogic-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optilogic/openapi/optilogic-storage-api-openapi.yml
- filename: optilogic-storage-custom-columns-api-openapi.yml
  format: yaml
  label: 'Optilogic storage : custom columns API'
  slug: optilogic-storage-custom-columns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optilogic/openapi/optilogic-storage-custom-columns-api-openapi.yml
- filename: optilogic-storage-custom-tables-api-openapi.yml
  format: yaml
  label: 'Optilogic storage : custom tables API'
  slug: optilogic-storage-custom-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optilogic/openapi/optilogic-storage-custom-tables-api-openapi.yml
- filename: optilogic-storage-labels-api-openapi.yml
  format: yaml
  label: 'Optilogic storage : labels API'
  slug: optilogic-storage-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optilogic/openapi/optilogic-storage-labels-api-openapi.yml
- filename: optilogic-storage-sharing-api-openapi.yml
  format: yaml
  label: 'Optilogic storage : sharing API'
  slug: optilogic-storage-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optilogic/openapi/optilogic-storage-sharing-api-openapi.yml
- filename: optilogic-storage-tags-api-openapi.yml
  format: yaml
  label: 'Optilogic storage : tags API'
  slug: optilogic-storage-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optilogic/openapi/optilogic-storage-tags-api-openapi.yml
- filename: optilogic-storage-templates-api-openapi.yml
  format: yaml
  label: 'Optilogic storage : templates API'
  slug: optilogic-storage-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optilogic/openapi/optilogic-storage-templates-api-openapi.yml
- filename: optilogic-utility-api-openapi.yml
  format: yaml
  label: Optilogic Utility API
  slug: optilogic-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optilogic/openapi/optilogic-utility-api-openapi.yml
- filename: optilogic-workspace-api-openapi.yml
  format: yaml
  label: Optilogic Workspace API
  slug: optilogic-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optilogic/openapi/optilogic-workspace-api-openapi.yml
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
  dnssec_validated: false
  domain: optilogic.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: optilogic.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 21:22:31 2027 GMT
  host: optilogic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 12:47:22 2027 GMT
  host: mcp.optilogic.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 00:53:59 2027 GMT
  host: api-docs.optilogic.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Optilogic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Optilogic, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Optilogic
provider_slug: optilogic
slug: optilogic-domain-security
source_filename: optilogic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: optilogic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 21:22:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.optilogic.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 12:47:22 2027 GMT\n  hsts: null\n- host: api-docs.optilogic.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:53:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: optilogic.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: optilogic.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/optilogic/security/optilogic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Supply Chain
- Supply Chain Design
- Network Optimization
- Simulation
- Optimization
- Logistics
- Analytics
- Artificial Intelligence
- Job
- Cloud
---
