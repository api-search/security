---
api_specs:
- filename: ubiquiti-devices-api-openapi.yml
  format: yaml
  label: Ubiquiti Devices API
  slug: ubiquiti-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-devices-api-openapi.yml
- filename: ubiquiti-hosts-api-openapi.yml
  format: yaml
  label: Ubiquiti Hosts API
  slug: ubiquiti-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-hosts-api-openapi.yml
- filename: ubiquiti-isp-metrics-api-openapi.yml
  format: yaml
  label: Ubiquiti ISP Metrics API
  slug: ubiquiti-isp-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-isp-metrics-api-openapi.yml
- filename: ubiquiti-sd-wan-api-openapi.yml
  format: yaml
  label: Ubiquiti SD-WAN API
  slug: ubiquiti-sd-wan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-sd-wan-api-openapi.yml
- filename: ubiquiti-sites-api-openapi.yml
  format: yaml
  label: Ubiquiti Sites API
  slug: ubiquiti-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-sites-api-openapi.yml
- filename: ubiquiti-access-points-api-openapi.yml
  format: yaml
  label: Ubiquiti Access Points API
  slug: ubiquiti-access-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-access-points-api-openapi.yml
- filename: ubiquiti-assets-api-openapi.yml
  format: yaml
  label: Ubiquiti Assets API
  slug: ubiquiti-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-assets-api-openapi.yml
- filename: ubiquiti-floor-plans-api-openapi.yml
  format: yaml
  label: Ubiquiti Floor Plans API
  slug: ubiquiti-floor-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-floor-plans-api-openapi.yml
- filename: ubiquiti-inventory-api-openapi.yml
  format: yaml
  label: Ubiquiti Inventory API
  slug: ubiquiti-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-inventory-api-openapi.yml
- filename: ubiquiti-project-api-openapi.yml
  format: yaml
  label: Ubiquiti Project API
  slug: ubiquiti-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-project-api-openapi.yml
- filename: ubiquiti-switches-api-openapi.yml
  format: yaml
  label: Ubiquiti Switches API
  slug: ubiquiti-switches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubiquiti/openapi/ubiquiti-switches-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ui.com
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
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - slack
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amplifi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
hosts:
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: www.ui.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: developer.ui.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 08:40:31 2027 GMT
  host: amplifi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ubiquiti Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ubiquiti, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ubiquiti
provider_slug: ubiquiti
slug: ubiquiti-domain-security
source_filename: ubiquiti-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ui.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.ui.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: amplifi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 08:40:31 2027 GMT\n  hsts: false\ndomains:\n- domain: ui.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amplifi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ubiquiti/security/ubiquiti-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Networking
- Wi-Fi
- Switching
- Routing
- Surveillance
- Access Control
- ISP
- WISP
- UniFi
- UISP
- Ampli FI
---
