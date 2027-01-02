---
api_specs:
- filename: veritas-netbackup-clients-api-openapi.yml
  format: yaml
  label: Veritas NetBackup Clients API
  slug: veritas-netbackup-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-netbackup/openapi/veritas-netbackup-clients-api-openapi.yml
- filename: veritas-netbackup-images-api-openapi.yml
  format: yaml
  label: Veritas NetBackup Images API
  slug: veritas-netbackup-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-netbackup/openapi/veritas-netbackup-images-api-openapi.yml
- filename: veritas-netbackup-jobs-api-openapi.yml
  format: yaml
  label: Veritas NetBackup Jobs API
  slug: veritas-netbackup-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-netbackup/openapi/veritas-netbackup-jobs-api-openapi.yml
- filename: veritas-netbackup-login-api-openapi.yml
  format: yaml
  label: Veritas NetBackup Login API
  slug: veritas-netbackup-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-netbackup/openapi/veritas-netbackup-login-api-openapi.yml
- filename: veritas-netbackup-policies-api-openapi.yml
  format: yaml
  label: Veritas NetBackup Policies API
  slug: veritas-netbackup-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritas-netbackup/openapi/veritas-netbackup-policies-api-openapi.yml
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
  domain: veritas.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - google
  - webex
hosts:
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: veritas.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: www.veritas.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Veritas NetBackup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veritas NetBackup, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Veritas NetBackup
provider_slug: veritas-netbackup
slug: veritas-netbackup-domain-security
source_filename: veritas-netbackup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veritas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\n- host: www.veritas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: veritas.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veritas-netbackup/security/veritas-netbackup-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Backup
- Data Protection
- Disaster Recovery
- Enterprise
- Recovery
- Storage
---
