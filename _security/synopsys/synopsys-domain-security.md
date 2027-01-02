---
api_specs:
- filename: cim-openapi.html
  format: yaml
  label: Synopsys Coverity REST API
  slug: coverity
  spec_type: OpenAPI
  url: https://documentation.blackduck.com/bundle/coverity-docs/page/cim-api-docs/openapi/cim-openapi.html
- filename: synopsys-entitlements-api-openapi.yml
  format: yaml
  label: Synopsys Entitlements API
  slug: synopsys-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synopsys/openapi/synopsys-entitlements-api-openapi.yml
- filename: synopsys-issues-api-openapi.yml
  format: yaml
  label: Synopsys Issues API
  slug: synopsys-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synopsys/openapi/synopsys-issues-api-openapi.yml
- filename: synopsys-licenses-api-openapi.yml
  format: yaml
  label: Synopsys Licenses API
  slug: synopsys-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synopsys/openapi/synopsys-licenses-api-openapi.yml
- filename: synopsys-projects-api-openapi.yml
  format: yaml
  label: Synopsys Projects API
  slug: synopsys-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synopsys/openapi/synopsys-projects-api-openapi.yml
- filename: synopsys-reports-api-openapi.yml
  format: yaml
  label: Synopsys Reports API
  slug: synopsys-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synopsys/openapi/synopsys-reports-api-openapi.yml
- filename: synopsys-scans-api-openapi.yml
  format: yaml
  label: Synopsys Scans API
  slug: synopsys-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synopsys/openapi/synopsys-scans-api-openapi.yml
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
  domain: synopsys.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - postman
hosts:
- cert_expires: Feb 10 20:59:15 2027 GMT
  host: www.synopsys.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: community.synopsys.com
  https: false
  https_record:
    present: false
- host: coverity.synopsys.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Synopsys Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Synopsys, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Synopsys
provider_slug: synopsys
slug: synopsys-domain-security
source_filename: synopsys-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.synopsys.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 20:59:15 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: community.synopsys.com\n  https_record:\n    present: false\n  https: false\n- host: coverity.synopsys.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: synopsys.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/synopsys/security/synopsys-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software Security
- Application Security Testing
- Static Analysis
- Software Composition Analysis
- EDA Tools
- Semiconductor Design
- Fortune 1000
- Developer Tools
---
