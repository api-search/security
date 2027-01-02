---
api_specs:
- filename: penn-medicine-bulk-data-api-openapi.yml
  format: yaml
  label: Penn Medicine Bulk Data API
  slug: penn-medicine-bulk-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penn-medicine/openapi/penn-medicine-bulk-data-api-openapi.yml
- filename: penn-medicine-patient-access-api-openapi.yml
  format: yaml
  label: Penn Medicine Patient Access API
  slug: penn-medicine-patient-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penn-medicine/openapi/penn-medicine-patient-access-api-openapi.yml
- filename: penn-medicine-provider-directory-api-openapi.yml
  format: yaml
  label: Penn Medicine Provider Directory API
  slug: penn-medicine-provider-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penn-medicine/openapi/penn-medicine-provider-directory-api-openapi.yml
- filename: penn-medicine-smart-api-openapi.yml
  format: yaml
  label: Penn Medicine SMART API
  slug: penn-medicine-smart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penn-medicine/openapi/penn-medicine-smart-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pennmedicine.org
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - globalsign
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
  domain: mypennmedicine.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - globalsign
hosts:
- cert_expires: May 27 16:18:03 2027 GMT
  host: www.pennmedicine.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 23:59:59 2027 GMT
  host: secure.mypennmedicine.org
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 23:59:59 2027 GMT
  host: secure3.pennmedicine.org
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
name: Penn Medicine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Penn Medicine, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Penn Medicine
provider_slug: penn-medicine
slug: penn-medicine-domain-security
source_filename: penn-medicine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pennmedicine.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 16:18:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: secure.mypennmedicine.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: secure3.pennmedicine.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pennmedicine.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mypennmedicine.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - globalsign\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/penn-medicine/security/penn-medicine-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Hospitals
- Academic Medical Center
- FHIR
- SMART on FHIR
- Patient Access
- Provider Directory
- CMS Interoperability
- US Core
- Bulk Data
- Epic
---
