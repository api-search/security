---
api_specs:
- filename: cloud-academy-learning-management-system-api-openapi.yml
  format: yaml
  label: Cloud Academy Learning Management System API
  slug: cloud-academy-learning-management-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloud-academy/openapi/cloud-academy-learning-management-system-api-openapi.yml
- filename: cloud-academy-organizations-api-openapi.yml
  format: yaml
  label: Cloud Academy Organizations API
  slug: cloud-academy-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloud-academy/openapi/cloud-academy-organizations-api-openapi.yml
- filename: cloud-academy-reports-api-openapi.yml
  format: yaml
  label: Cloud Academy Reports API
  slug: cloud-academy-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloud-academy/openapi/cloud-academy-reports-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cloudacademy.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
- bimi: false
  caa:
  - 2 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 4 issue "certainly.com"
  - 1 issue "letsencrypt.org"
  - 5 issue "godaddy.com"
  - 3 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qa.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - miro
  - webex
hosts:
- cert_expires: Jun 24 02:58:38 2027 GMT
  host: cloudacademy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: platform.qa.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cloud Academy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloud Academy, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cloud Academy
provider_slug: cloud-academy
slug: cloud-academy-domain-security
source_filename: cloud-academy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cloudacademy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 02:58:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: platform.qa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cloudacademy.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: qa.com\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 2 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 4 issue \"certainly.com\"\n  - 1 issue \"letsencrypt.org\"\n  - 5 issue \"godaddy.com\"\n  - 3 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - miro\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloud-academy/security/cloud-academy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Training
- Education
- LMS
- Cloud Computing
- Skills
- Reporting
- E-Learning
---
