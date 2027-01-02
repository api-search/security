---
api_specs:
- filename: sysaid-activities-api-openapi.yml
  format: yaml
  label: SysAid Activities API
  slug: sysaid-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-activities-api-openapi.yml
- filename: sysaid-agents-api-openapi.yml
  format: yaml
  label: SysAid Agents API
  slug: sysaid-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-agents-api-openapi.yml
- filename: sysaid-assets-api-openapi.yml
  format: yaml
  label: SysAid Assets API
  slug: sysaid-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-assets-api-openapi.yml
- filename: sysaid-attachments-api-openapi.yml
  format: yaml
  label: SysAid Attachments API
  slug: sysaid-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-attachments-api-openapi.yml
- filename: sysaid-auth-api-openapi.yml
  format: yaml
  label: SysAid Auth API
  slug: sysaid-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-auth-api-openapi.yml
- filename: sysaid-companies-api-openapi.yml
  format: yaml
  label: SysAid Companies API
  slug: sysaid-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-companies-api-openapi.yml
- filename: sysaid-groups-api-openapi.yml
  format: yaml
  label: SysAid Groups API
  slug: sysaid-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-groups-api-openapi.yml
- filename: sysaid-licensemanager-api-openapi.yml
  format: yaml
  label: SysAid LicenseManager API
  slug: sysaid-licensemanager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-licensemanager-api-openapi.yml
- filename: sysaid-servicerecords-api-openapi.yml
  format: yaml
  label: SysAid ServiceRecords API
  slug: sysaid-servicerecords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-servicerecords-api-openapi.yml
- filename: sysaid-templates-api-openapi.yml
  format: yaml
  label: SysAid Templates API
  slug: sysaid-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-templates-api-openapi.yml
- filename: sysaid-utilities-api-openapi.yml
  format: yaml
  label: SysAid Utilities API
  slug: sysaid-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-utilities-api-openapi.yml
- filename: sysaid-webhooks-api-openapi.yml
  format: yaml
  label: SysAid Webhooks API
  slug: sysaid-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-webhooks-api-openapi.yml
- filename: sysaid-cis-api-openapi.yml
  format: yaml
  label: SysAid C Is API
  slug: sysaid-cis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-cis-api-openapi.yml
- filename: sysaid-action-items-api-openapi.yml
  format: yaml
  label: SysAid Action Items API
  slug: sysaid-action-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-action-items-api-openapi.yml
- filename: sysaid-end-users-api-openapi.yml
  format: yaml
  label: SysAid End Users API
  slug: sysaid-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-end-users-api-openapi.yml
- filename: sysaid-related-items-api-openapi.yml
  format: yaml
  label: SysAid Related Items API
  slug: sysaid-related-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysaid/openapi/sysaid-related-items-api-openapi.yml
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
  domain: sysaid.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sysaidit.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 12 22:33:11 2027 GMT
  host: www.sysaid.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 14:26:54 2027 GMT
  host: developers.sysaid.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: your-account.sysaidit.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SysAid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SysAid, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SysAid
provider_slug: sysaid
slug: sysaid-domain-security
source_filename: sysaid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sysaid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:33:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.sysaid.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:26:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: your-account.sysaidit.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sysaid.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n- domain: sysaidit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sysaid/security/sysaid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ITSM
- Help Desk
- Asset Management
- Ticketing
- Service Desk
---
