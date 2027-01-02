---
api_specs:
- filename: exotel-asyncapi.yml
  format: yaml
  label: Exotel AgentStream Voice Streaming API
  slug: exotel-agentstream-voice-streaming-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/exotel/asyncapi/exotel-asyncapi.yml
- filename: exotel-call-details-api-openapi.yml
  format: yaml
  label: Exotel Call Details API
  slug: exotel-call-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exotel/openapi/exotel-call-details-api-openapi.yml
- filename: exotel-campaigns-api-openapi.yml
  format: yaml
  label: Exotel Campaigns API
  slug: exotel-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exotel/openapi/exotel-campaigns-api-openapi.yml
- filename: exotel-numbers-api-openapi.yml
  format: yaml
  label: Exotel Numbers API
  slug: exotel-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exotel/openapi/exotel-numbers-api-openapi.yml
- filename: exotel-sms-api-openapi.yml
  format: yaml
  label: Exotel SMS API
  slug: exotel-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exotel/openapi/exotel-sms-api-openapi.yml
- filename: exotel-voice-api-openapi.yml
  format: yaml
  label: Exotel Voice API
  slug: exotel-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exotel/openapi/exotel-voice-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:itadmin@exotel.com"
  - 0 issue "amazon.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: exotel.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - atlassian
  - cisco
  - google
  - hubspot
  - microsoft
  - postman
hosts:
- cert_expires: Feb 20 05:08:07 2027 GMT
  host: exotel.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: developer.exotel.com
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
- cert_expires: May 28 08:59:35 2027 GMT
  host: api.exotel.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Exotel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exotel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Exotel
provider_slug: exotel
slug: exotel-domain-security
source_filename: exotel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: exotel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 05:08:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.exotel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.exotel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 08:59:35 2027 GMT\n  hsts: null\ndomains:\n- domain: exotel.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:itadmin@exotel.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - atlassian\n  - cisco\n  - google\n  - hubspot\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exotel/security/exotel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Telephony
- Voice
- SMS
- India
- CPaaS
- Call Center
- IVR
- Numbers
- Communications
- Customer Engagement
- Real-Time
---
