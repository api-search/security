---
api_specs:
- filename: wfhalert-com-health-api-openapi.yml
  format: yaml
  label: WFH Alert Health API
  slug: wfhalert-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wfhalert-com/openapi/wfhalert-com-health-api-openapi.yml
- filename: wfhalert-com-integrations-api-openapi.yml
  format: yaml
  label: WFH Alert Integrations API
  slug: wfhalert-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wfhalert-com/openapi/wfhalert-com-integrations-api-openapi.yml
- filename: wfhalert-com-jobs-api-openapi.yml
  format: yaml
  label: WFH Alert Jobs API
  slug: wfhalert-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wfhalert-com/openapi/wfhalert-com-jobs-api-openapi.yml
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
  domain: wfhalert.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 11:46:18 2027 GMT
  host: www.wfhalert.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WFH Alert Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WFH Alert, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WFH Alert
provider_slug: wfhalert-com
slug: wfhalert-com-domain-security
source_filename: wfhalert-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wfhalert.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 11:46:18 2027 GMT\n  hsts: false\ndomains:\n- domain: wfhalert.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wfhalert-com/security/wfhalert-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Remote Jobs
- Job Alerts
- Entry-Level
- Data Entry
- Customer Service
---
