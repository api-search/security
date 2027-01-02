---
api_specs:
- filename: hawksoft-agencies-api-openapi.yml
  format: yaml
  label: HawkSoft Agencies API
  slug: hawksoft-agencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hawksoft/openapi/hawksoft-agencies-api-openapi.yml
- filename: hawksoft-attachments-api-openapi.yml
  format: yaml
  label: HawkSoft Attachments API
  slug: hawksoft-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hawksoft/openapi/hawksoft-attachments-api-openapi.yml
- filename: hawksoft-clients-api-openapi.yml
  format: yaml
  label: HawkSoft Clients API
  slug: hawksoft-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hawksoft/openapi/hawksoft-clients-api-openapi.yml
- filename: hawksoft-log-entries-api-openapi.yml
  format: yaml
  label: HawkSoft Log Entries API
  slug: hawksoft-log-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hawksoft/openapi/hawksoft-log-entries-api-openapi.yml
- filename: hawksoft-receipts-api-openapi.yml
  format: yaml
  label: HawkSoft Receipts API
  slug: hawksoft-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hawksoft/openapi/hawksoft-receipts-api-openapi.yml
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
  domain: hawksoft.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hawksoft.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: www.hawksoft.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: partner.hawksoft.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: integration.hawksoft.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HawkSoft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HawkSoft, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HawkSoft
provider_slug: hawksoft
slug: hawksoft-domain-security
source_filename: hawksoft-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hawksoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: false\n- host: partner.hawksoft.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: false\n- host: integration.hawksoft.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hawksoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: hawksoft.app\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hawksoft/security/hawksoft-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Insurance
- Agency Management System
- AMS
- Insurtech
- Property and Casualty
- Partner API
- Gated API
---
