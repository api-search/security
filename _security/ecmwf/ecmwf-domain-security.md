---
api_specs:
- filename: ecmwf-data-stores-processing-openapi.yml
  format: yaml
  label: ECMWF Data Stores Processing API
  slug: ecmwf-data-stores-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecmwf/openapi/ecmwf-data-stores-processing-openapi.yml
- filename: ecmwf-data-stores-catalogue-openapi.yml
  format: yaml
  label: ECMWF Data Stores STAC Catalogue API
  slug: ecmwf-data-stores-stac-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecmwf/openapi/ecmwf-data-stores-catalogue-openapi.yml
- filename: ecmwf-data-stores-profiles-openapi.yml
  format: yaml
  label: ECMWF Data Stores Profile API
  slug: ecmwf-data-stores-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecmwf/openapi/ecmwf-data-stores-profiles-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "awstrust.com "
  - 0 issue "amazon.com "
  - 0 issue "amazontrust.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ecmwf.int
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: copernicus.eu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 26 15:24:33 2027 GMT
  host: www.ecmwf.int
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 02:42:00 2027 GMT
  host: cds.climate.copernicus.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 09:59:02 2027 GMT
  host: api.ecmwf.int
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ECMWF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ECMWF, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ECMWF
provider_slug: ecmwf
slug: ecmwf-domain-security
source_filename: ecmwf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ecmwf.int\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 26 15:24:33 2027 GMT\n  hsts: false\n- host: cds.climate.copernicus.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 02:42:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ecmwf.int\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 09:59:02 2027 GMT\n  hsts: null\ndomains:\n- domain: ecmwf.int\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"awstrust.com \"\n  - 0 issue \"amazon.com \"\n  - 0 issue \"amazontrust.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: copernicus.eu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecmwf/security/ecmwf-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Weather
- Meteorology
- Forecasting
- Climate
- Open Data
- Research
- Intergovernmental
---
