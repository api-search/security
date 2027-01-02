---
api_specs:
- filename: dentsply-sirona-devices-api-openapi.yml
  format: yaml
  label: Dentsply Sirona Devices API
  slug: dentsply-sirona-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dentsply-sirona/openapi/dentsply-sirona-devices-api-openapi.yml
- filename: dentsply-sirona-exposures-api-openapi.yml
  format: yaml
  label: Dentsply Sirona Exposures API
  slug: dentsply-sirona-exposures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dentsply-sirona/openapi/dentsply-sirona-exposures-api-openapi.yml
- filename: dentsply-sirona-filters-api-openapi.yml
  format: yaml
  label: Dentsply Sirona Filters API
  slug: dentsply-sirona-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dentsply-sirona/openapi/dentsply-sirona-filters-api-openapi.yml
- filename: dentsply-sirona-generators-api-openapi.yml
  format: yaml
  label: Dentsply Sirona Generators API
  slug: dentsply-sirona-generators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dentsply-sirona/openapi/dentsply-sirona-generators-api-openapi.yml
- filename: dentsply-sirona-images-api-openapi.yml
  format: yaml
  label: Dentsply Sirona Images API
  slug: dentsply-sirona-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dentsply-sirona/openapi/dentsply-sirona-images-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dentsplysirona.com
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
  - miro
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dscore.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 22 17:28:05 2027 GMT
  host: www.dentsplysirona.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 11:53:42 2027 GMT
  host: open.dscore.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 11 08:44:11 2027 GMT
  host: api.dscore.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dentsply Sirona Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dentsply Sirona, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Dentsply Sirona
provider_slug: dentsply-sirona
slug: dentsply-sirona-domain-security
source_filename: dentsply-sirona-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dentsplysirona.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 17:28:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: open.dscore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 11:53:42 2027 GMT\n  hsts: false\n- host: api.dscore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 08:44:11 2027 GMT\n  hsts: null\ndomains:\n- domain: dentsplysirona.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dscore.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dentsply-sirona/security/dentsply-sirona-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CAD/CAM
- CEREC
- Dental
- DS Core
- Imaging
- Intraoral Imaging
- Lab Management
- Medical Devices
- Practice Management
- Fortune 1000
---
