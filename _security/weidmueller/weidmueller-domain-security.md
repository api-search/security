---
api_specs:
- filename: weidmueller-variable-nats-asyncapi.yml
  format: yaml
  label: Weidmüller u-OS Data Hub Variable-NATS API
  slug: u-os-data-hub-variable-nats-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/weidmueller/asyncapi/weidmueller-variable-nats-asyncapi.yml
- filename: weidmueller-consumer-api-openapi.yml
  format: yaml
  label: Weidmüller Consumer API
  slug: weidmueller-consumer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-consumer-api-openapi.yml
- filename: weidmueller-firewall-api-openapi.yml
  format: yaml
  label: Weidmüller Firewall API
  slug: weidmueller-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-firewall-api-openapi.yml
- filename: weidmueller-logging-api-openapi.yml
  format: yaml
  label: Weidmüller Logging API
  slug: weidmueller-logging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-logging-api-openapi.yml
- filename: weidmueller-network-api-openapi.yml
  format: yaml
  label: Weidmüller Network API
  slug: weidmueller-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-network-api-openapi.yml
- filename: weidmueller-operations-api-openapi.yml
  format: yaml
  label: Weidmüller Operations API
  slug: weidmueller-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-operations-api-openapi.yml
- filename: weidmueller-ping-api-openapi.yml
  format: yaml
  label: Weidmüller Ping API
  slug: weidmueller-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-ping-api-openapi.yml
- filename: weidmueller-realtime-api-openapi.yml
  format: yaml
  label: Weidmüller Realtime API
  slug: weidmueller-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-realtime-api-openapi.yml
- filename: weidmueller-recovery-api-openapi.yml
  format: yaml
  label: Weidmüller Recovery API
  slug: weidmueller-recovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-recovery-api-openapi.yml
- filename: weidmueller-security-api-openapi.yml
  format: yaml
  label: Weidmüller Security API
  slug: weidmueller-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-security-api-openapi.yml
- filename: weidmueller-serial-interfaces-api-openapi.yml
  format: yaml
  label: Weidmüller Serial Interfaces API
  slug: weidmueller-serial-interfaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-serial-interfaces-api-openapi.yml
- filename: weidmueller-syslog-api-openapi.yml
  format: yaml
  label: Weidmüller Syslog API
  slug: weidmueller-syslog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-syslog-api-openapi.yml
- filename: weidmueller-system-api-openapi.yml
  format: yaml
  label: Weidmüller System API
  slug: weidmueller-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-system-api-openapi.yml
- filename: weidmueller-time-api-openapi.yml
  format: yaml
  label: Weidmüller Time API
  slug: weidmueller-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-time-api-openapi.yml
- filename: weidmueller-update-api-openapi.yml
  format: yaml
  label: Weidmüller Update API
  slug: weidmueller-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-update-api-openapi.yml
- filename: weidmueller-open-api-api-openapi.yml
  format: yaml
  label: Weidmüller Open API
  slug: weidmueller-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weidmueller/openapi/weidmueller-open-api-api-openapi.yml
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
  domain: weidmueller.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: www.weidmueller.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 15:42:16 2027 GMT
  host: support.weidmueller.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Weidmüller Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weidmüller, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Weidmüller
provider_slug: weidmueller
slug: weidmueller-domain-security
source_filename: weidmueller-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.weidmueller.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: null\n- host: support.weidmueller.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 28 15:42:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: weidmueller.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weidmueller/security/weidmueller-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Industrial Automation
- Industrial Connectivity
- Edge Computing
- Industrial IoT
- u-OS
- Manufacturing
---
