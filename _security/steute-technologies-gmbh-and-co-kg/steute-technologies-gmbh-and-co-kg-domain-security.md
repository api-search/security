---
api_specs:
- filename: steute-technologies-gmbh-and-co-kg-access-point-api-openapi.yml
  format: yaml
  label: steute Technologies GmbH & Co. KG Access Point API
  slug: steute-technologies-gmbh-and-co-kg-access-point-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steute-technologies-gmbh-and-co-kg/openapi/steute-technologies-gmbh-and-co-kg-access-point-api-openapi.yml
- filename: steute-technologies-gmbh-and-co-kg-auth-api-openapi.yml
  format: yaml
  label: steute Technologies GmbH & Co. KG Auth API
  slug: steute-technologies-gmbh-and-co-kg-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steute-technologies-gmbh-and-co-kg/openapi/steute-technologies-gmbh-and-co-kg-auth-api-openapi.yml
- filename: steute-technologies-gmbh-and-co-kg-history-api-openapi.yml
  format: yaml
  label: steute Technologies GmbH & Co. KG History API
  slug: steute-technologies-gmbh-and-co-kg-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steute-technologies-gmbh-and-co-kg/openapi/steute-technologies-gmbh-and-co-kg-history-api-openapi.yml
- filename: steute-technologies-gmbh-and-co-kg-notification-config-api-openapi.yml
  format: yaml
  label: steute Technologies GmbH & Co. KG Notification Config API
  slug: steute-technologies-gmbh-and-co-kg-notification-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steute-technologies-gmbh-and-co-kg/openapi/steute-technologies-gmbh-and-co-kg-notification-config-api-openapi.yml
- filename: steute-technologies-gmbh-and-co-kg-switch-api-openapi.yml
  format: yaml
  label: steute Technologies GmbH & Co. KG Switch API
  slug: steute-technologies-gmbh-and-co-kg-switch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steute-technologies-gmbh-and-co-kg/openapi/steute-technologies-gmbh-and-co-kg-switch-api-openapi.yml
- filename: steute-technologies-gmbh-and-co-kg-switch-group-api-openapi.yml
  format: yaml
  label: steute Technologies GmbH & Co. KG Switch Group API
  slug: steute-technologies-gmbh-and-co-kg-switch-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steute-technologies-gmbh-and-co-kg/openapi/steute-technologies-gmbh-and-co-kg-switch-group-api-openapi.yml
- filename: steute-technologies-gmbh-and-co-kg-system-status-api-openapi.yml
  format: yaml
  label: steute Technologies GmbH & Co. KG System Status API
  slug: steute-technologies-gmbh-and-co-kg-system-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steute-technologies-gmbh-and-co-kg/openapi/steute-technologies-gmbh-and-co-kg-system-status-api-openapi.yml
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
  domain: steute.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nexy.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 20:17:51 2027 GMT
  host: www.steute.com
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 00:04:28 2027 GMT
  host: docs.nexy.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 192.168.3.32
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: steute Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for steute Technologies, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: steute Technologies
provider_slug: steute-technologies-gmbh-and-co-kg
slug: steute-technologies-gmbh-and-co-kg-domain-security
source_filename: steute-technologies-gmbh-and-co-kg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.steute.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 20:17:51 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: docs.nexy.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 00:04:28 2027 GMT\n  hsts: false\n- host: 192.168.3.32\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: steute.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nexy.net\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/steute-technologies-gmbh-and-co-kg/security/steute-technologies-gmbh-and-co-kg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Industrial
- Manufacturing
- Industrial IoT
- Wireless
- Sensors
- Switches
- Intralogistics
- Automation
- Medical Devices
---
