---
api_specs:
- filename: zoho-recruit-candidates-api-openapi.yml
  format: yaml
  label: Zoho Recruit Candidates API
  slug: zoho-recruit-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-recruit/openapi/zoho-recruit-candidates-api-openapi.yml
- filename: zoho-recruit-job-openings-api-openapi.yml
  format: yaml
  label: Zoho Recruit Job Openings API
  slug: zoho-recruit-job-openings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-recruit/openapi/zoho-recruit-job-openings-api-openapi.yml
- filename: zoho-recruit-zoho-recruit-api-api-openapi.yml
  format: yaml
  label: Zoho Recruit Zoho Recruit API
  slug: zoho-recruit-zoho-recruit-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-recruit/openapi/zoho-recruit-zoho-recruit-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zoho.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - hubspot
  - openai
  - postman
  - zoom
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.zoho.com
  hsts: true
  hsts_max_age: 64072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: recruit.zoho.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: mcp.zoho.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zoho Recruit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoho Recruit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zoho Recruit
provider_slug: zoho-recruit
slug: zoho-recruit-domain-security
source_filename: zoho-recruit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zoho.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 64072000\n- host: recruit.zoho.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: null\n- host: mcp.zoho.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zoho.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - openai\n  - postman\n  - zoom\n  mx: 3\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoho-recruit/security/zoho-recruit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Applicant Tracking
- Recruiting
- Recruitment CRM
- Human Resources
- Zoho
---
