---
api_specs:
- filename: cloudtalk-agents-api-openapi.yml
  format: yaml
  label: CloudTalk Agents API
  slug: cloudtalk-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-agents-api-openapi.yml
- filename: cloudtalk-bulks-api-openapi.yml
  format: yaml
  label: CloudTalk Bulks API
  slug: cloudtalk-bulks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-bulks-api-openapi.yml
- filename: cloudtalk-calls-api-openapi.yml
  format: yaml
  label: CloudTalk Calls API
  slug: cloudtalk-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-calls-api-openapi.yml
- filename: cloudtalk-campaigns-api-openapi.yml
  format: yaml
  label: CloudTalk Campaigns API
  slug: cloudtalk-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-campaigns-api-openapi.yml
- filename: cloudtalk-contacts-api-openapi.yml
  format: yaml
  label: CloudTalk Contacts API
  slug: cloudtalk-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-contacts-api-openapi.yml
- filename: cloudtalk-conversation-intelligence-api-openapi.yml
  format: yaml
  label: CloudTalk Conversation Intelligence API
  slug: cloudtalk-conversation-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-conversation-intelligence-api-openapi.yml
- filename: cloudtalk-cuecard-api-openapi.yml
  format: yaml
  label: CloudTalk CueCard API
  slug: cloudtalk-cuecard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-cuecard-api-openapi.yml
- filename: cloudtalk-groups-api-openapi.yml
  format: yaml
  label: CloudTalk Groups API
  slug: cloudtalk-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-groups-api-openapi.yml
- filename: cloudtalk-numbers-api-openapi.yml
  format: yaml
  label: CloudTalk Numbers API
  slug: cloudtalk-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-numbers-api-openapi.yml
- filename: cloudtalk-sms-api-openapi.yml
  format: yaml
  label: CloudTalk Sms API
  slug: cloudtalk-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-sms-api-openapi.yml
- filename: cloudtalk-voiceagent-api-openapi.yml
  format: yaml
  label: CloudTalk VoiceAgent API
  slug: cloudtalk-voiceagent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-voiceagent-api-openapi.yml
- filename: cloudtalk-contact-tags-api-openapi.yml
  format: yaml
  label: CloudTalk Contact tags API
  slug: cloudtalk-contact-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-contact-tags-api-openapi.yml
- filename: cloudtalk-dialer-api-openapi.yml
  format: yaml
  label: CloudTalk Dialer API
  slug: cloudtalk-dialer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-dialer-api-openapi.yml
- filename: cloudtalk-utilities-api-openapi.yml
  format: yaml
  label: CloudTalk Utilities API
  slug: cloudtalk-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-utilities-api-openapi.yml
- filename: cloudtalk-webhooks-api-openapi.yml
  format: yaml
  label: CloudTalk Webhooks API
  slug: cloudtalk-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudtalk/openapi/cloudtalk-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cloudtalk.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
  - openai
  - slack
hosts:
- cert_expires: Mar 10 00:30:50 2027 GMT
  host: www.cloudtalk.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 08:16:16 2027 GMT
  host: developers.cloudtalk.io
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
- cert_expires: Feb 13 08:16:16 2027 GMT
  host: my.cloudtalk.io
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CloudTalk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CloudTalk, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: CloudTalk
provider_slug: cloudtalk
slug: cloudtalk-domain-security
source_filename: cloudtalk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloudtalk.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 00:30:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.cloudtalk.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 08:16:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: my.cloudtalk.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 08:16:16 2027 GMT\n  hsts: null\ndomains:\n- domain: cloudtalk.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\
  \n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudtalk/security/cloudtalk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Communications
- Voice
- VoIP
- Call Center
- Contact Center
- CCaaS
- Telephony
- SMS
- Conversation Intelligence
---
