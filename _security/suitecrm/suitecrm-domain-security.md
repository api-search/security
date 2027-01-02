---
api_specs:
- filename: suitecrm-access-token-api-openapi.yml
  format: yaml
  label: SuiteCRM Access Token API
  slug: suitecrm-access-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suitecrm/openapi/suitecrm-access-token-api-openapi.yml
- filename: suitecrm-authorize-api-openapi.yml
  format: yaml
  label: SuiteCRM Authorize API
  slug: suitecrm-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suitecrm/openapi/suitecrm-authorize-api-openapi.yml
- filename: suitecrm-current-user-api-openapi.yml
  format: yaml
  label: SuiteCRM Current User API
  slug: suitecrm-current-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suitecrm/openapi/suitecrm-current-user-api-openapi.yml
- filename: suitecrm-listview-api-openapi.yml
  format: yaml
  label: SuiteCRM Listview API
  slug: suitecrm-listview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suitecrm/openapi/suitecrm-listview-api-openapi.yml
- filename: suitecrm-logout-api-openapi.yml
  format: yaml
  label: SuiteCRM Logout API
  slug: suitecrm-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suitecrm/openapi/suitecrm-logout-api-openapi.yml
- filename: suitecrm-meta-api-openapi.yml
  format: yaml
  label: SuiteCRM Meta API
  slug: suitecrm-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suitecrm/openapi/suitecrm-meta-api-openapi.yml
- filename: suitecrm-module-api-openapi.yml
  format: yaml
  label: SuiteCRM Module API
  slug: suitecrm-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suitecrm/openapi/suitecrm-module-api-openapi.yml
- filename: suitecrm-search-defs-api-openapi.yml
  format: yaml
  label: SuiteCRM Search Defs API
  slug: suitecrm-search-defs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suitecrm/openapi/suitecrm-search-defs-api-openapi.yml
- filename: suitecrm-user-preferences-api-openapi.yml
  format: yaml
  label: SuiteCRM User Preferences API
  slug: suitecrm-user-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suitecrm/openapi/suitecrm-user-preferences-api-openapi.yml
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
  domain: suitecrm.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 17:44:49 2027 GMT
  host: suitecrm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 28 13:43:45 2027 GMT
  host: docs.suitecrm.com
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
name: SuiteCRM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SuiteCRM, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SuiteCRM
provider_slug: suitecrm
slug: suitecrm-domain-security
source_filename: suitecrm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: suitecrm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 18 17:44:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.suitecrm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 13:43:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: suitecrm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suitecrm/security/suitecrm-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- CRM
- Open Source
- Software-as-a-Service
- Self-Hosted
- Enterprise
---
