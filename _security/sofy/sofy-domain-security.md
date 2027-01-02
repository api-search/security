---
api_specs:
- filename: sofy-applications-api-openapi.yml
  format: yaml
  label: SOFY Applications API
  slug: sofy-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sofy/openapi/sofy-applications-api-openapi.yml
- filename: sofy-scheduled-runs-api-openapi.yml
  format: yaml
  label: SOFY Scheduled Runs API
  slug: sofy-scheduled-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sofy/openapi/sofy-scheduled-runs-api-openapi.yml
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
  domain: sofy.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Dec 28 05:54:47 2026 GMT
  host: sofy.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 17:25:25 2027 GMT
  host: docs.sofy.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 18 08:15:54 2027 GMT
  host: public.sofy.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SOFY Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SOFY, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SOFY
provider_slug: sofy
slug: sofy-domain-security
source_filename: sofy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sofy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 05:54:47 2026 GMT\n  hsts: false\n- host: docs.sofy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:25:25 2027 GMT\n  hsts: false\n- host: public.sofy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 08:15:54 2027 GMT\n  hsts: null\ndomains:\n- domain: sofy.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sofy/security/sofy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI Testing
- Test Automation
- Mobile Testing
- QA
- No-Code
- Continuous Testing
- DevOps
---
