---
api_specs:
- filename: datto-v2-account-api-openapi.yml
  format: yaml
  label: Datto /v2/account API
  slug: datto-v2-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datto/openapi/datto-v2-account-api-openapi.yml
- filename: datto-v2-activity-logs-api-openapi.yml
  format: yaml
  label: Datto /v2/activity-logs API
  slug: datto-v2-activity-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datto/openapi/datto-v2-activity-logs-api-openapi.yml
- filename: datto-v2-alert-api-openapi.yml
  format: yaml
  label: Datto /v2/alert API
  slug: datto-v2-alert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datto/openapi/datto-v2-alert-api-openapi.yml
- filename: datto-v2-audit-api-openapi.yml
  format: yaml
  label: Datto /v2/audit API
  slug: datto-v2-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datto/openapi/datto-v2-audit-api-openapi.yml
- filename: datto-v2-device-api-openapi.yml
  format: yaml
  label: Datto /v2/device API
  slug: datto-v2-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datto/openapi/datto-v2-device-api-openapi.yml
- filename: datto-v2-filter-api-openapi.yml
  format: yaml
  label: Datto /v2/filter API
  slug: datto-v2-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datto/openapi/datto-v2-filter-api-openapi.yml
- filename: datto-v2-job-api-openapi.yml
  format: yaml
  label: Datto /v2/job API
  slug: datto-v2-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datto/openapi/datto-v2-job-api-openapi.yml
- filename: datto-v2-site-api-openapi.yml
  format: yaml
  label: Datto /v2/site API
  slug: datto-v2-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datto/openapi/datto-v2-site-api-openapi.yml
- filename: datto-v2-system-api-openapi.yml
  format: yaml
  label: Datto /v2/system API
  slug: datto-v2-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datto/openapi/datto-v2-system-api-openapi.yml
- filename: datto-v2-user-api-openapi.yml
  format: yaml
  label: Datto /v2/user API
  slug: datto-v2-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datto/openapi/datto-v2-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "Digicert.com"
  - 0 issue "sectigo.com"
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "godaddy.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: datto.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: centrastage.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: www.datto.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: rmm.datto.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 17 06:35:58 2027 GMT
  host: concord-api.centrastage.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Datto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datto, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Datto
provider_slug: datto
slug: datto-domain-security
source_filename: datto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.datto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: rmm.datto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: false\n- host: concord-api.centrastage.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 17 06:35:58 2027 GMT\n  hsts: null\ndomains:\n- domain: datto.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"Digicert.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n \
  \ - microsoft\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: centrastage.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datto/security/datto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Protection
- Backup
- Disaster Recovery
- Managed Service Providers
- RMM
- Endpoint Management
- Cybersecurity
- IT Operations
- SaaS Protection
---
