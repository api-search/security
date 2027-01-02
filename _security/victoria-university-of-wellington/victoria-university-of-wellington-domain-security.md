---
api_specs:
- filename: victoria-university-of-wellington-researchrepository-api-openapi.yml
  format: yaml
  label: Victoria University of Wellington Research Repository API
  slug: victoria-university-of-wellington-researchrepository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victoria-university-of-wellington/openapi/victoria-university-of-wellington-researchrepository-api-openapi.yml
- filename: victoria-university-of-wellington-website-api-openapi.yml
  format: yaml
  label: Victoria University of Wellington Website API
  slug: victoria-university-of-wellington-website-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victoria-university-of-wellington/openapi/victoria-university-of-wellington-website-api-openapi.yml
- filename: victoria-university-of-wellington-identity-federation-api-openapi.yml
  format: yaml
  label: Victoria University of Wellington Identity Federation API
  slug: victoria-university-of-wellington-identity-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/victoria-university-of-wellington/openapi/victoria-university-of-wellington-identity-federation-api-openapi.yml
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
  domain: wgtn.ac.nz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "digicert.com"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: victoria.ac.nz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - globalsign
  - google
hosts:
- cert_expires: Feb 12 18:36:12 2027 GMT
  host: www.wgtn.ac.nz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 10 23:59:59 2027 GMT
  host: openaccess.wgtn.ac.nz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 04:10:15 2027 GMT
  host: tewaharoa.victoria.ac.nz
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
name: Victoria University of Wellington Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Victoria University of Wellington, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Victoria University of Wellington
provider_slug: victoria-university-of-wellington
slug: victoria-university-of-wellington-domain-security
source_filename: victoria-university-of-wellington-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wgtn.ac.nz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 18:36:12 2027 GMT\n  hsts: false\n- host: openaccess.wgtn.ac.nz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 23:59:59 2027 GMT\n  hsts: false\n- host: tewaharoa.victoria.ac.nz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 04:10:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wgtn.ac.nz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n-\
  \ domain: victoria.ac.nz\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - globalsign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/victoria-university-of-wellington/security/victoria-university-of-wellington-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- New Zealand
- Public Research University
- Research
- Open Access
- Research Repository
- Institutional Repository
- OAI-PMH
- DSpace
- Library
- Course Catalog
- Identity Federation
- Research Computing
---
