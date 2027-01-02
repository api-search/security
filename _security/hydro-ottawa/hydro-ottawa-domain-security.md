---
api_specs:
- filename: hydro-ottawa-applicationinformation-api-openapi.yml
  format: yaml
  label: Hydro Ottawa Application Information API
  slug: hydro-ottawa-applicationinformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydro-ottawa/openapi/hydro-ottawa-applicationinformation-api-openapi.yml
- filename: hydro-ottawa-authorization-api-openapi.yml
  format: yaml
  label: Hydro Ottawa Authorization API
  slug: hydro-ottawa-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydro-ottawa/openapi/hydro-ottawa-authorization-api-openapi.yml
- filename: hydro-ottawa-batch-api-openapi.yml
  format: yaml
  label: Hydro Ottawa Batch API
  slug: hydro-ottawa-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydro-ottawa/openapi/hydro-ottawa-batch-api-openapi.yml
- filename: hydro-ottawa-usagepoint-api-openapi.yml
  format: yaml
  label: Hydro Ottawa Usage Point API
  slug: hydro-ottawa-usagepoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hydro-ottawa/openapi/hydro-ottawa-usagepoint-api-openapi.yml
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
  domain: hydroottawa.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hydroottawagroup.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 12:03:08 2027 GMT
  host: hydroottawa.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 13:06:04 2027 GMT
  host: hydroottawagroup.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 21:27:54 2027 GMT
  host: sandbox.greenbuttonalliance.org
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hydro Ottawa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hydro Ottawa, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Hydro Ottawa
provider_slug: hydro-ottawa
slug: hydro-ottawa-domain-security
source_filename: hydro-ottawa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hydroottawa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:03:08 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: hydroottawagroup.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 13:06:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: sandbox.greenbuttonalliance.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 21:27:54 2027 GMT\n  hsts: null\ndomains:\n- domain: hydroottawa.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: hydroottawagroup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hydro-ottawa/security/hydro-ottawa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Energy
- Canada
- Ontario
- Utilities
- Electricity
- Electricity Distribution
- Smart Metering
- Green Button
- ESPI
- Municipal Utility
- Renewables
- Hydroelectric
- Solar
- Demand Response
- Grid
---
