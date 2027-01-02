---
api_specs:
- filename: danish-meteorological-institutes-climatedata-api-openapi.yml
  format: yaml
  label: Danish Meteorological Institutes Climate Data API
  slug: danish-meteorological-institutes-climatedata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danish-meteorological-institutes/openapi/danish-meteorological-institutes-climatedata-api-openapi.yml
- filename: danish-meteorological-institutes-lightningdata-api-openapi.yml
  format: yaml
  label: Danish Meteorological Institutes Lightning Data API
  slug: danish-meteorological-institutes-lightningdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danish-meteorological-institutes/openapi/danish-meteorological-institutes-lightningdata-api-openapi.yml
- filename: danish-meteorological-institutes-metobs-api-openapi.yml
  format: yaml
  label: Danish Meteorological Institutes Met Obs API
  slug: danish-meteorological-institutes-metobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danish-meteorological-institutes/openapi/danish-meteorological-institutes-metobs-api-openapi.yml
- filename: danish-meteorological-institutes-oceanobs-api-openapi.yml
  format: yaml
  label: Danish Meteorological Institutes Ocean Obs API
  slug: danish-meteorological-institutes-oceanobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danish-meteorological-institutes/openapi/danish-meteorological-institutes-oceanobs-api-openapi.yml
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
  dnssec_validated: true
  domain: dmi.dk
  mta_sts: false
  mx: 8
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: govcloud.dk
  mta_sts: false
  mx: 8
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 08:34:53 2027 GMT
  host: www.dmi.dk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 00:26:51 2027 GMT
  host: opendatadocs.dmi.govcloud.dk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: opendataapi.dmi.dk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Danish Meteorological Institutes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Danish Meteorological Institutes, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Danish Meteorological Institutes
provider_slug: danish-meteorological-institutes
slug: danish-meteorological-institutes-domain-security
source_filename: danish-meteorological-institutes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dmi.dk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:34:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: opendatadocs.dmi.govcloud.dk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:26:51 2027 GMT\n  hsts: null\n- host: opendataapi.dmi.dk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: dmi.dk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - microsoft\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: govcloud.dk\n  dnssec:\
  \ true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/danish-meteorological-institutes/security/danish-meteorological-institutes-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Climate
- Environment
- Lightning
- Meteorological
- Ocean
- Open Data
- Weather
---
