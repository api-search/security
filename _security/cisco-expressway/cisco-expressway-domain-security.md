---
api_specs:
- filename: cisco-expressway-admin-account-api-openapi.yml
  format: yaml
  label: Cisco Expressway Admin Account API
  slug: cisco-expressway-admin-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-admin-account-api-openapi.yml
- filename: cisco-expressway-alarms-api-openapi.yml
  format: yaml
  label: Cisco Expressway Alarms API
  slug: cisco-expressway-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-alarms-api-openapi.yml
- filename: cisco-expressway-calls-api-openapi.yml
  format: yaml
  label: Cisco Expressway Calls API
  slug: cisco-expressway-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-calls-api-openapi.yml
- filename: cisco-expressway-dns-api-openapi.yml
  format: yaml
  label: Cisco Expressway DNS API
  slug: cisco-expressway-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-dns-api-openapi.yml
- filename: cisco-expressway-licensing-api-openapi.yml
  format: yaml
  label: Cisco Expressway Licensing API
  slug: cisco-expressway-licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-licensing-api-openapi.yml
- filename: cisco-expressway-ntp-api-openapi.yml
  format: yaml
  label: Cisco Expressway NTP API
  slug: cisco-expressway-ntp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-ntp-api-openapi.yml
- filename: cisco-expressway-registrations-api-openapi.yml
  format: yaml
  label: Cisco Expressway Registrations API
  slug: cisco-expressway-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-registrations-api-openapi.yml
- filename: cisco-expressway-resource-usage-api-openapi.yml
  format: yaml
  label: Cisco Expressway Resource Usage API
  slug: cisco-expressway-resource-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-resource-usage-api-openapi.yml
- filename: cisco-expressway-search-rules-api-openapi.yml
  format: yaml
  label: Cisco Expressway Search Rules API
  slug: cisco-expressway-search-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-search-rules-api-openapi.yml
- filename: cisco-expressway-sftp-api-openapi.yml
  format: yaml
  label: Cisco Expressway SFTP API
  slug: cisco-expressway-sftp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-sftp-api-openapi.yml
- filename: cisco-expressway-sip-api-openapi.yml
  format: yaml
  label: Cisco Expressway SIP API
  slug: cisco-expressway-sip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-sip-api-openapi.yml
- filename: cisco-expressway-system-api-openapi.yml
  format: yaml
  label: Cisco Expressway System API
  slug: cisco-expressway-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-system-api-openapi.yml
- filename: cisco-expressway-system-status-api-openapi.yml
  format: yaml
  label: Cisco Expressway System Status API
  slug: cisco-expressway-system-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-system-status-api-openapi.yml
- filename: cisco-expressway-transforms-api-openapi.yml
  format: yaml
  label: Cisco Expressway Transforms API
  slug: cisco-expressway-transforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-transforms-api-openapi.yml
- filename: cisco-expressway-upgrade-api-openapi.yml
  format: yaml
  label: Cisco Expressway Upgrade API
  slug: cisco-expressway-upgrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-upgrade-api-openapi.yml
- filename: cisco-expressway-zones-api-openapi.yml
  format: yaml
  label: Cisco Expressway Zones API
  slug: cisco-expressway-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-expressway/openapi/cisco-expressway-zones-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 128 issuewild "ssl.com"
  - 128 iodef "mailto:infosec@cisco.com"
  - 128 issuewild "identrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cisco.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - postman
  - stripe
  - twilio
hosts:
- cert_expires: May 22 03:13:44 2027 GMT
  host: developer.cisco.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 20 20:22:31 2027 GMT
  host: www.cisco.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cisco Expressway Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cisco Expressway, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cisco Expressway
provider_slug: cisco-expressway
slug: cisco-expressway-domain-security
source_filename: cisco-expressway-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.cisco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 03:13:44 2027 GMT\n  hsts: null\n- host: www.cisco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 20:22:31 2027 GMT\n  hsts: null\ndomains:\n- domain: cisco.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 128 issuewild \"ssl.com\"\n  - 128 iodef \"mailto:infosec@cisco.com\"\n  - 128 issuewild \"identrust.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - postman\n  - stripe\n  - twilio\n  mx: 3\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cisco-expressway/security/cisco-expressway-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Collaboration
- Firewall Traversal
- H.323
- Session Border Controller
- SIP
- Unified Communications
- Video Conferencing
---
