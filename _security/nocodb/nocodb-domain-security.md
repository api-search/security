---
api_specs:
- filename: nocodb-attachments-api-openapi.yml
  format: yaml
  label: NocoDB Attachments API
  slug: nocodb-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nocodb/openapi/nocodb-attachments-api-openapi.yml
- filename: nocodb-auth-api-openapi.yml
  format: yaml
  label: NocoDB Auth API
  slug: nocodb-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nocodb/openapi/nocodb-auth-api-openapi.yml
- filename: nocodb-bases-api-openapi.yml
  format: yaml
  label: NocoDB Bases API
  slug: nocodb-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nocodb/openapi/nocodb-bases-api-openapi.yml
- filename: nocodb-fields-api-openapi.yml
  format: yaml
  label: NocoDB Fields API
  slug: nocodb-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nocodb/openapi/nocodb-fields-api-openapi.yml
- filename: nocodb-hooks-api-openapi.yml
  format: yaml
  label: NocoDB Hooks API
  slug: nocodb-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nocodb/openapi/nocodb-hooks-api-openapi.yml
- filename: nocodb-links-api-openapi.yml
  format: yaml
  label: NocoDB Links API
  slug: nocodb-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nocodb/openapi/nocodb-links-api-openapi.yml
- filename: nocodb-records-api-openapi.yml
  format: yaml
  label: NocoDB Records API
  slug: nocodb-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nocodb/openapi/nocodb-records-api-openapi.yml
- filename: nocodb-tables-api-openapi.yml
  format: yaml
  label: NocoDB Tables API
  slug: nocodb-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nocodb/openapi/nocodb-tables-api-openapi.yml
- filename: nocodb-views-api-openapi.yml
  format: yaml
  label: NocoDB Views API
  slug: nocodb-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nocodb/openapi/nocodb-views-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:support@nocodb.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nocodb.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: nocodb.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: app.nocodb.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NocoDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NocoDB, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: NocoDB
provider_slug: nocodb
slug: nocodb-domain-security
source_filename: nocodb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nocodb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.nocodb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: nocodb.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:support@nocodb.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nocodb/security/nocodb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- No-Code
- Low-Code
- Airtable Alternative
- Open Source
- Spreadsheets
- REST API
- Self-Hosted
---
