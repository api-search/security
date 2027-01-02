---
api_specs:
- filename: unqork-applications-api-openapi.yml
  format: yaml
  label: Unqork Applications API
  slug: unqork-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-applications-api-openapi.yml
- filename: unqork-authentication-api-openapi.yml
  format: yaml
  label: Unqork Authentication API
  slug: unqork-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-authentication-api-openapi.yml
- filename: unqork-credentials-api-openapi.yml
  format: yaml
  label: Unqork Credentials API
  slug: unqork-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-credentials-api-openapi.yml
- filename: unqork-data-collections-api-openapi.yml
  format: yaml
  label: Unqork Data Collections API
  slug: unqork-data-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-data-collections-api-openapi.yml
- filename: unqork-data-model-records-api-openapi.yml
  format: yaml
  label: Unqork Data Model Records API
  slug: unqork-data-model-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-data-model-records-api-openapi.yml
- filename: unqork-global-variables-api-openapi.yml
  format: yaml
  label: Unqork Global Variables API
  slug: unqork-global-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-global-variables-api-openapi.yml
- filename: unqork-groups-api-openapi.yml
  format: yaml
  label: Unqork Groups API
  slug: unqork-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-groups-api-openapi.yml
- filename: unqork-logs-api-openapi.yml
  format: yaml
  label: Unqork Logs API
  slug: unqork-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-logs-api-openapi.yml
- filename: unqork-modules-api-openapi.yml
  format: yaml
  label: Unqork Modules API
  slug: unqork-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-modules-api-openapi.yml
- filename: unqork-promotions-api-openapi.yml
  format: yaml
  label: Unqork Promotions API
  slug: unqork-promotions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-promotions-api-openapi.yml
- filename: unqork-query-api-openapi.yml
  format: yaml
  label: Unqork Query API
  slug: unqork-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-query-api-openapi.yml
- filename: unqork-revisions-api-openapi.yml
  format: yaml
  label: Unqork Revisions API
  slug: unqork-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-revisions-api-openapi.yml
- filename: unqork-search-configs-api-openapi.yml
  format: yaml
  label: Unqork Search Configs API
  slug: unqork-search-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-search-configs-api-openapi.yml
- filename: unqork-submissions-api-openapi.yml
  format: yaml
  label: Unqork Submissions API
  slug: unqork-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-submissions-api-openapi.yml
- filename: unqork-transforms-api-openapi.yml
  format: yaml
  label: Unqork Transforms API
  slug: unqork-transforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-transforms-api-openapi.yml
- filename: unqork-users-api-openapi.yml
  format: yaml
  label: Unqork Users API
  slug: unqork-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-users-api-openapi.yml
- filename: unqork-workflow-api-openapi.yml
  format: yaml
  label: Unqork Workflow API
  slug: unqork-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unqork/openapi/unqork-workflow-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: unqork.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - miro
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "csc.com"
  - 0 issue "cscglobal.com"
  - 0 issue "godaddy.com"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unqork.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 20:19:15 2027 GMT
  host: unqork.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: developers.unqork.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 00:10:52 2027 GMT
  host: training.unqork.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Unqork Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unqork, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Unqork
provider_slug: unqork
slug: unqork-domain-security
source_filename: unqork-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unqork.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 20:19:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.unqork.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: false\n- host: training.unqork.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 00:10:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: unqork.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - miro\n  mx: 6\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: unqork.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"csc.com\"\n  - 0 issue \"cscglobal.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unqork/security/unqork-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- No-Code
- Low-Code
- Application Development
- Enterprise Software
- Platform-as-a-Service
- Workflows
- Financial Services
- Insurance
- Government
- Application Modernization
---
