---
api_specs:
- filename: us-citizenship-and-immigration-services-case-status-api-openapi.yml
  format: yaml
  label: US Citizenship and Immigration Services Case Status API
  slug: us-citizenship-and-immigration-services-case-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-citizenship-and-immigration-services/openapi/us-citizenship-and-immigration-services-case-status-api-openapi.yml
- filename: us-citizenship-and-immigration-services-foia-requests-api-openapi.yml
  format: yaml
  label: US Citizenship and Immigration Services FOIA Requests API
  slug: us-citizenship-and-immigration-services-foia-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-citizenship-and-immigration-services/openapi/us-citizenship-and-immigration-services-foia-requests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: uscis.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May  4 23:59:59 2027 GMT
  host: developer.uscis.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: api-int.uscis.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: US Citizenship and Immigration Services Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US Citizenship and Immigration Services, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: US Citizenship and Immigration Services
provider_slug: us-citizenship-and-immigration-services
slug: us-citizenship-and-immigration-services-domain-security
source_filename: us-citizenship-and-immigration-services-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.uscis.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-int.uscis.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: uscis.gov\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/us-citizenship-and-immigration-services/security/us-citizenship-and-immigration-services-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Immigration
- Citizenship
- Case Status
- FOIA
---
