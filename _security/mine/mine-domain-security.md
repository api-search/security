---
api_specs:
- filename: mine-aispm-api-openapi.yml
  format: yaml
  label: MINE Aispm API
  slug: mine-aispm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-aispm-api-openapi.yml
- filename: mine-aispmdeviceflags-api-openapi.yml
  format: yaml
  label: MINE AispmDeviceFlags API
  slug: mine-aispmdeviceflags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-aispmdeviceflags-api-openapi.yml
- filename: mine-aispmenroll-api-openapi.yml
  format: yaml
  label: MINE AispmEnroll API
  slug: mine-aispmenroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-aispmenroll-api-openapi.yml
- filename: mine-aispmenrollmenttokens-api-openapi.yml
  format: yaml
  label: MINE AispmEnrollmentTokens API
  slug: mine-aispmenrollmenttokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-aispmenrollmenttokens-api-openapi.yml
- filename: mine-aispmingest-api-openapi.yml
  format: yaml
  label: MINE AispmIngest API
  slug: mine-aispmingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-aispmingest-api-openapi.yml
- filename: mine-aispminsights-api-openapi.yml
  format: yaml
  label: MINE AispmInsights API
  slug: mine-aispminsights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-aispminsights-api-openapi.yml
- filename: mine-aispmpublicagents-api-openapi.yml
  format: yaml
  label: MINE AispmPublicAgents API
  slug: mine-aispmpublicagents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-aispmpublicagents-api-openapi.yml
- filename: mine-aispmpublicdevices-api-openapi.yml
  format: yaml
  label: MINE AispmPublicDevices API
  slug: mine-aispmpublicdevices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-aispmpublicdevices-api-openapi.yml
- filename: mine-assessment-api-openapi.yml
  format: yaml
  label: MINE Assessment API
  slug: mine-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-assessment-api-openapi.yml
- filename: mine-assessmenttemplate-api-openapi.yml
  format: yaml
  label: MINE AssessmentTemplate API
  slug: mine-assessmenttemplate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-assessmenttemplate-api-openapi.yml
- filename: mine-employee-api-openapi.yml
  format: yaml
  label: MINE Employee API
  slug: mine-employee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-employee-api-openapi.yml
- filename: mine-evidencesearch-api-openapi.yml
  format: yaml
  label: MINE EvidenceSearch API
  slug: mine-evidencesearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-evidencesearch-api-openapi.yml
- filename: mine-partners-api-openapi.yml
  format: yaml
  label: MINE Partners API
  slug: mine-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-partners-api-openapi.yml
- filename: mine-privacyrightspublic-api-openapi.yml
  format: yaml
  label: MINE PrivacyRightsPublic API
  slug: mine-privacyrightspublic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-privacyrightspublic-api-openapi.yml
- filename: mine-system-api-openapi.yml
  format: yaml
  label: MINE System API
  slug: mine-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-system-api-openapi.yml
- filename: mine-test-api-openapi.yml
  format: yaml
  label: MINE Test API
  slug: mine-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-test-api-openapi.yml
- filename: mine-tickets-api-openapi.yml
  format: yaml
  label: MINE Tickets API
  slug: mine-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-tickets-api-openapi.yml
- filename: mine-webhooks-api-openapi.yml
  format: yaml
  label: MINE Webhooks API
  slug: mine-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mine/openapi/mine-webhooks-api-openapi.yml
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
  domain: mineos.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - slack
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: saymine.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - postman
  - slack
hosts:
- cert_expires: Feb 24 10:48:43 2027 GMT
  host: www.mineos.ai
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
- cert_expires: Feb 21 05:15:09 2027 GMT
  host: developers.mineos.ai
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
- cert_expires: Jan 22 20:49:30 2027 GMT
  host: api.portal.saymine.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MINE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MINE, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MINE
provider_slug: mine
slug: mine-domain-security
source_filename: mine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mineos.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 10:48:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.mineos.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 05:15:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.portal.saymine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 20:49:30 2027 GMT\n  hsts: null\ndomains:\n- domain: mineos.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n\
  \  - slack\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: saymine.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mine/security/mine-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Privacy
- Data Governance
- Privacy Operations
- Consent Management
- AI Governance
- Third-Party Risk Management
- Compliance
- Security
---
