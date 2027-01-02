---
api_specs:
- filename: yr-no-alerts-api-openapi.yml
  format: yaml
  label: Yr Alerts API
  slug: yr-no-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yr-no/openapi/yr-no-alerts-api-openapi.yml
- filename: yr-no-data-api-openapi.yml
  format: yaml
  label: Yr Data API
  slug: yr-no-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yr-no/openapi/yr-no-data-api-openapi.yml
- filename: yr-no-metadata-api-openapi.yml
  format: yaml
  label: Yr Metadata API
  slug: yr-no-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yr-no/openapi/yr-no-metadata-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: yr.no
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: met.no
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - dropbox
  - google
  - microsoft
hosts:
- cert_expires: Jun  1 23:59:59 2027 GMT
  host: www.yr.no
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 19 04:59:51 2027 GMT
  host: frost.met.no
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 25 21:33:18 2027 GMT
  host: api.met.no
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Yr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yr, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Yr
provider_slug: yr-no
slug: yr-no-domain-security
source_filename: yr-no-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.yr.no\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: frost.met.no\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 04:59:51 2027 GMT\n  hsts: false\n- host: api.met.no\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 21:33:18 2027 GMT\n  hsts: false\ndomains:\n- domain: yr.no\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: met.no\n  dnssec: true\n  dnssec_validated: true\n\
  \  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yr-no/security/yr-no-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Weather
- Forecast
- Meteorology
- Climate
- Norway
- Nordic
- Open Data
- Aviation Weather
- Marine Weather
- Alerts
---
