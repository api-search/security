---
api_specs:
- filename: vertiv-alarms-api-openapi.yml
  format: yaml
  label: Vertiv Alarms API
  slug: vertiv-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertiv/openapi/vertiv-alarms-api-openapi.yml
- filename: vertiv-assets-api-openapi.yml
  format: yaml
  label: Vertiv Assets API
  slug: vertiv-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertiv/openapi/vertiv-assets-api-openapi.yml
- filename: vertiv-authentication-api-openapi.yml
  format: yaml
  label: Vertiv Authentication API
  slug: vertiv-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertiv/openapi/vertiv-authentication-api-openapi.yml
- filename: vertiv-circuits-api-openapi.yml
  format: yaml
  label: Vertiv Circuits API
  slug: vertiv-circuits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertiv/openapi/vertiv-circuits-api-openapi.yml
- filename: vertiv-devices-api-openapi.yml
  format: yaml
  label: Vertiv Devices API
  slug: vertiv-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertiv/openapi/vertiv-devices-api-openapi.yml
- filename: vertiv-racks-api-openapi.yml
  format: yaml
  label: Vertiv Racks API
  slug: vertiv-racks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertiv/openapi/vertiv-racks-api-openapi.yml
- filename: vertiv-sensors-api-openapi.yml
  format: yaml
  label: Vertiv Sensors API
  slug: vertiv-sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertiv/openapi/vertiv-sensors-api-openapi.yml
- filename: vertiv-datasets-api-openapi.yml
  format: yaml
  label: Vertiv Datasets API
  slug: vertiv-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertiv/openapi/vertiv-datasets-api-openapi.yml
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
  domain: vertiv.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - dropbox
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: geistglobal.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - dropbox
  - microsoft
hosts:
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: www.vertiv.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 18:46:53 2027 GMT
  host: www.geistglobal.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vertiv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vertiv, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vertiv
provider_slug: vertiv
slug: vertiv-domain-security
source_filename: vertiv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vertiv.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.geistglobal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 18:46:53 2027 GMT\n  hsts: null\ndomains:\n- domain: vertiv.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: geistglobal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - dropbox\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vertiv/security/vertiv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Critical Infrastructure
- Data Center
- DCIM
- Infrastructure Monitoring
- Power Management
- UPS
---
