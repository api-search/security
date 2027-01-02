---
api_specs:
- filename: cradlepoint-accounts-api-openapi.yml
  format: yaml
  label: Cradlepoint Accounts API
  slug: cradlepoint-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cradlepoint/openapi/cradlepoint-accounts-api-openapi.yml
- filename: cradlepoint-alertpushdestinations-api-openapi.yml
  format: yaml
  label: Cradlepoint AlertPushDestinations API
  slug: cradlepoint-alertpushdestinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cradlepoint/openapi/cradlepoint-alertpushdestinations-api-openapi.yml
- filename: cradlepoint-alerts-api-openapi.yml
  format: yaml
  label: Cradlepoint Alerts API
  slug: cradlepoint-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cradlepoint/openapi/cradlepoint-alerts-api-openapi.yml
- filename: cradlepoint-groups-api-openapi.yml
  format: yaml
  label: Cradlepoint Groups API
  slug: cradlepoint-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cradlepoint/openapi/cradlepoint-groups-api-openapi.yml
- filename: cradlepoint-locations-api-openapi.yml
  format: yaml
  label: Cradlepoint Locations API
  slug: cradlepoint-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cradlepoint/openapi/cradlepoint-locations-api-openapi.yml
- filename: cradlepoint-netdevices-api-openapi.yml
  format: yaml
  label: Cradlepoint NetDevices API
  slug: cradlepoint-netdevices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cradlepoint/openapi/cradlepoint-netdevices-api-openapi.yml
- filename: cradlepoint-routers-api-openapi.yml
  format: yaml
  label: Cradlepoint Routers API
  slug: cradlepoint-routers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cradlepoint/openapi/cradlepoint-routers-api-openapi.yml
- filename: cradlepoint-activity-logs-api-openapi.yml
  format: yaml
  label: Cradlepoint Activity Logs API
  slug: cradlepoint-activity-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cradlepoint/openapi/cradlepoint-activity-logs-api-openapi.yml
- filename: cradlepoint-alert-rules-api-openapi.yml
  format: yaml
  label: Cradlepoint Alert Rules API
  slug: cradlepoint-alert-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cradlepoint/openapi/cradlepoint-alert-rules-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cradlepoint.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar 15 15:43:40 2027 GMT
  host: cradlepoint.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 29 17:01:50 2027 GMT
  host: customer.cradlepoint.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 10:25:18 2027 GMT
  host: developer.cradlepoint.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cradlepoint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cradlepoint, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cradlepoint
provider_slug: cradlepoint
slug: cradlepoint-domain-security
source_filename: cradlepoint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cradlepoint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 15:43:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: customer.cradlepoint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 17:01:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.cradlepoint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 10:25:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cradlepoint.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cradlepoint/security/cradlepoint-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Wireless WAN
- 5G
- LTE
- Edge
- Branch Networking
- SD-WAN
- SASE
- Router
- In-Vehicle
- IoT
- Cellular
- Private 5G
- Net Cloud
- Ericsson
---
