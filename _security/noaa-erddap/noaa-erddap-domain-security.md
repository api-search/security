---
api_specs:
- filename: noaa-erddap-data-access-api-openapi.yml
  format: yaml
  label: NOAA ERDDAP Data Access API
  slug: noaa-erddap-data-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-erddap/openapi/noaa-erddap-data-access-api-openapi.yml
- filename: noaa-erddap-discovery-api-openapi.yml
  format: yaml
  label: NOAA ERDDAP Discovery API
  slug: noaa-erddap-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-erddap/openapi/noaa-erddap-discovery-api-openapi.yml
- filename: noaa-erddap-files-api-openapi.yml
  format: yaml
  label: NOAA ERDDAP Files API
  slug: noaa-erddap-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-erddap/openapi/noaa-erddap-files-api-openapi.yml
- filename: noaa-erddap-metadata-api-openapi.yml
  format: yaml
  label: NOAA ERDDAP Metadata API
  slug: noaa-erddap-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-erddap/openapi/noaa-erddap-metadata-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "godaddy.com"
  - 0 issue "entrust.net"
  - 0 issue "amazon.com"
  - 0 issue "ssl.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: noaa.gov
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "starfieldtech.com"
  - 0 issuewild "starfieldtech.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ioos.us
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 18:18:55 2027 GMT
  host: noaa.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 19 23:59:59 2027 GMT
  host: coastwatch.pfeg.noaa.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  2 00:11:23 2027 GMT
  host: erddap.ioos.us
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NOAA ERDDAP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NOAA ERDDAP, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: NOAA ERDDAP
provider_slug: noaa-erddap
slug: noaa-erddap-domain-security
source_filename: noaa-erddap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: noaa.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 28 18:18:55 2027 GMT\n  hsts: null\n- host: coastwatch.pfeg.noaa.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: erddap.ioos.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  2 00:11:23 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: noaa.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  -\
  \ docusign\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ioos.us\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"starfieldtech.com\"\n  - 0 issuewild \"starfieldtech.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/noaa-erddap/security/noaa-erddap-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Oceanography
- Meteorology
- Climate
- Environmental Data
- gridded data
- Tabular Data
- Scientific Data
- Government
- NOAA
- Open Data
---
