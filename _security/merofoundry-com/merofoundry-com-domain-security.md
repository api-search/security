---
api_specs:
- filename: merofoundry-com-forms-api-openapi.yml
  format: yaml
  label: MeroFoundry Forms API
  slug: merofoundry-com-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merofoundry-com/openapi/merofoundry-com-forms-api-openapi.yml
- filename: merofoundry-com-pages-api-openapi.yml
  format: yaml
  label: MeroFoundry Pages API
  slug: merofoundry-com-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merofoundry-com/openapi/merofoundry-com-pages-api-openapi.yml
- filename: merofoundry-com-public-api-openapi.yml
  format: yaml
  label: MeroFoundry Public API
  slug: merofoundry-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merofoundry-com/openapi/merofoundry-com-public-api-openapi.yml
- filename: merofoundry-com-push-devices-api-openapi.yml
  format: yaml
  label: MeroFoundry push devices API
  slug: merofoundry-com-push-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merofoundry-com/openapi/merofoundry-com-push-devices-api-openapi.yml
- filename: merofoundry-com-records-api-openapi.yml
  format: yaml
  label: MeroFoundry Records API
  slug: merofoundry-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merofoundry-com/openapi/merofoundry-com-records-api-openapi.yml
- filename: merofoundry-com-stats-api-openapi.yml
  format: yaml
  label: MeroFoundry Stats API
  slug: merofoundry-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merofoundry-com/openapi/merofoundry-com-stats-api-openapi.yml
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
  domain: merofoundry.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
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
  domain: merofoundry.app
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 25 01:35:01 2027 GMT
  host: merofoundry.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 23:50:37 2027 GMT
  host: docs.merofoundry.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 23:50:37 2027 GMT
  host: api.merofoundry.app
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
name: MeroFoundry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MeroFoundry, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MeroFoundry
provider_slug: merofoundry-com
slug: merofoundry-com-domain-security
source_filename: merofoundry-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: merofoundry.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 01:35:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.merofoundry.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:50:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.merofoundry.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:50:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: merofoundry.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: merofoundry.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/merofoundry-com/security/merofoundry-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Platform
- Application Development
- Low-Code
- Privacy
---
