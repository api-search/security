---
api_specs:
- filename: tive-alerts-api-openapi.yml
  format: yaml
  label: Tive Alerts API
  slug: tive-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tive/openapi/tive-alerts-api-openapi.yml
- filename: tive-authentication-api-openapi.yml
  format: yaml
  label: Tive Authentication API
  slug: tive-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tive/openapi/tive-authentication-api-openapi.yml
- filename: tive-devices-api-openapi.yml
  format: yaml
  label: Tive Devices API
  slug: tive-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tive/openapi/tive-devices-api-openapi.yml
- filename: tive-sensor-data-api-openapi.yml
  format: yaml
  label: Tive Sensor Data API
  slug: tive-sensor-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tive/openapi/tive-sensor-data-api-openapi.yml
- filename: tive-shipments-api-openapi.yml
  format: yaml
  label: Tive Shipments API
  slug: tive-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tive/openapi/tive-shipments-api-openapi.yml
- filename: tive-webhooks-api-openapi.yml
  format: yaml
  label: Tive Webhooks API
  slug: tive-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tive/openapi/tive-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:security@tive.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tive.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - slack
  - stripe
hosts:
- cert_expires: Feb  9 09:44:23 2027 GMT
  host: www.tive.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 06:53:36 2027 GMT
  host: developers.tive.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: api.tive.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tive, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tive
provider_slug: tive
slug: tive-domain-security
source_filename: tive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tive.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 09:44:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.tive.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:53:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tive.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tive.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\
  \n  - 0 iodef \"mailto:security@tive.com\"\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - slack\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tive/security/tive-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Supply Chain
- Shipment Visibility
- Logistics
- IoT
- Trackers
- Real-Time
---
