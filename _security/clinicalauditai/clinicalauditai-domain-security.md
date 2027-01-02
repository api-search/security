---
api_specs:
- filename: clinicalauditai-audits-api-openapi.yml
  format: yaml
  label: ClinicalAuditAI Audits API
  slug: clinicalauditai-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clinicalauditai/openapi/clinicalauditai-audits-api-openapi.yml
- filename: clinicalauditai-client-settings-api-openapi.yml
  format: yaml
  label: ClinicalAuditAI Client Settings API
  slug: clinicalauditai-client-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clinicalauditai/openapi/clinicalauditai-client-settings-api-openapi.yml
- filename: clinicalauditai-health-api-openapi.yml
  format: yaml
  label: ClinicalAuditAI Health API
  slug: clinicalauditai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clinicalauditai/openapi/clinicalauditai-health-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clinicalauditai.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 21:12:35 2027 GMT
  host: www.clinicalauditai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 21:12:35 2027 GMT
  host: clinicalauditai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ClinicalAuditAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClinicalAuditAI, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ClinicalAuditAI
provider_slug: clinicalauditai
slug: clinicalauditai-domain-security
source_filename: clinicalauditai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clinicalauditai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:12:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: clinicalauditai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:12:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: clinicalauditai.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clinicalauditai/security/clinicalauditai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Clinical Audits
- Automation
---
