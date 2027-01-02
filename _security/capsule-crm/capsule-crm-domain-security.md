---
api_specs:
- filename: capsule-crm-entries-api-openapi.yml
  format: yaml
  label: Capsule CRM Entries API
  slug: capsule-crm-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capsule-crm/openapi/capsule-crm-entries-api-openapi.yml
- filename: capsule-crm-opportunities-api-openapi.yml
  format: yaml
  label: Capsule CRM Opportunities API
  slug: capsule-crm-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capsule-crm/openapi/capsule-crm-opportunities-api-openapi.yml
- filename: capsule-crm-parties-api-openapi.yml
  format: yaml
  label: Capsule CRM Parties API
  slug: capsule-crm-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capsule-crm/openapi/capsule-crm-parties-api-openapi.yml
- filename: capsule-crm-projects-api-openapi.yml
  format: yaml
  label: Capsule CRM Projects API
  slug: capsule-crm-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capsule-crm/openapi/capsule-crm-projects-api-openapi.yml
- filename: capsule-crm-tasks-api-openapi.yml
  format: yaml
  label: Capsule CRM Tasks API
  slug: capsule-crm-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capsule-crm/openapi/capsule-crm-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:caa-iodef@zestia.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: capsulecrm.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - zoom
hosts:
- cert_expires: Jun 26 06:26:35 2027 GMT
  host: capsulecrm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 13:31:59 2027 GMT
  host: developer.capsulecrm.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: api.capsulecrm.com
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
name: Capsule CRM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Capsule CRM, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Capsule CRM
provider_slug: capsule-crm
slug: capsule-crm-domain-security
source_filename: capsule-crm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: capsulecrm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 06:26:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.capsulecrm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 13:31:59 2027 GMT\n  hsts: false\n- host: api.capsulecrm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: capsulecrm.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:caa-iodef@zestia.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capsule-crm/security/capsule-crm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- Sales
- Contacts
- Pipeline Management
- Task
- Project
- Small Business
---
