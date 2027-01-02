---
api_specs:
- filename: finddoc-ca-clinics-api-openapi.yml
  format: yaml
  label: FindDoc Clinics API
  slug: finddoc-ca-clinics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finddoc-ca/openapi/finddoc-ca-clinics-api-openapi.yml
- filename: finddoc-ca-doctors-api-openapi.yml
  format: yaml
  label: FindDoc Doctors API
  slug: finddoc-ca-doctors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finddoc-ca/openapi/finddoc-ca-doctors-api-openapi.yml
- filename: finddoc-ca-health-api-openapi.yml
  format: yaml
  label: FindDoc Health API
  slug: finddoc-ca-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finddoc-ca/openapi/finddoc-ca-health-api-openapi.yml
- filename: finddoc-ca-metadata-api-openapi.yml
  format: yaml
  label: FindDoc Metadata API
  slug: finddoc-ca-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finddoc-ca/openapi/finddoc-ca-metadata-api-openapi.yml
- filename: finddoc-ca-specialists-api-openapi.yml
  format: yaml
  label: FindDoc Specialists API
  slug: finddoc-ca-specialists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finddoc-ca/openapi/finddoc-ca-specialists-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: finddoc.ca
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rapidapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - dropbox
  - google
  - microsoft
hosts:
- cert_expires: Mar  7 10:05:46 2027 GMT
  host: finddoc.ca
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 09:55:19 2027 GMT
  host: www.finddoc.ca
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: finddoc.p.rapidapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FindDoc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FindDoc, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: FindDoc
provider_slug: finddoc-ca
slug: finddoc-ca-domain-security
source_filename: finddoc-ca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finddoc.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 10:05:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.finddoc.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 09:55:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: finddoc.p.rapidapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: finddoc.ca\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: rapidapi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finddoc-ca/security/finddoc-ca-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Healthcare
- Doctors
- Clinics
- Canada
---
