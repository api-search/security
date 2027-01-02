---
api_specs:
- filename: axuall-actor-api-openapi.yml
  format: yaml
  label: Axuall Actor API
  slug: axuall-actor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-actor-api-openapi.yml
- filename: axuall-address-deduplications-api-openapi.yml
  format: yaml
  label: Axuall Address Deduplications API
  slug: axuall-address-deduplications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-address-deduplications-api-openapi.yml
- filename: axuall-agent-api-openapi.yml
  format: yaml
  label: Axuall Agent API
  slug: axuall-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-agent-api-openapi.yml
- filename: axuall-authentication-api-openapi.yml
  format: yaml
  label: Axuall Authentication API
  slug: axuall-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-authentication-api-openapi.yml
- filename: axuall-case-log-artifact-api-openapi.yml
  format: yaml
  label: Axuall Case Log Artifact API
  slug: axuall-case-log-artifact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-case-log-artifact-api-openapi.yml
- filename: axuall-documents-api-openapi.yml
  format: yaml
  label: Axuall Documents API
  slug: axuall-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-documents-api-openapi.yml
- filename: axuall-email-api-openapi.yml
  format: yaml
  label: Axuall Email API
  slug: axuall-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-email-api-openapi.yml
- filename: axuall-facilities-api-openapi.yml
  format: yaml
  label: Axuall Facilities API
  slug: axuall-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-facilities-api-openapi.yml
- filename: axuall-fsmb-artifact-api-openapi.yml
  format: yaml
  label: Axuall FSMB Artifact API
  slug: axuall-fsmb-artifact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-fsmb-artifact-api-openapi.yml
- filename: axuall-invite-api-openapi.yml
  format: yaml
  label: Axuall Invite API
  slug: axuall-invite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-invite-api-openapi.yml
- filename: axuall-monitoring-reports-api-openapi.yml
  format: yaml
  label: Axuall Monitoring reports API
  slug: axuall-monitoring-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-monitoring-reports-api-openapi.yml
- filename: axuall-provider-preview-api-openapi.yml
  format: yaml
  label: Axuall Provider Preview API
  slug: axuall-provider-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-provider-preview-api-openapi.yml
- filename: axuall-providers-api-openapi.yml
  format: yaml
  label: Axuall Providers API
  slug: axuall-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-providers-api-openapi.yml
- filename: axuall-recipes-api-openapi.yml
  format: yaml
  label: Axuall Recipes API
  slug: axuall-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-recipes-api-openapi.yml
- filename: axuall-tasks-api-openapi.yml
  format: yaml
  label: Axuall Tasks API
  slug: axuall-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axuall/openapi/axuall-tasks-api-openapi.yml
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
  domain: axuall.com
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
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 30 20:34:38 2027 GMT
  host: axuall.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: axuall.readme.io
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
- cert_expires: Jun 28 00:26:14 2027 GMT
  host: api.axuall.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Axuall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Axuall, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Axuall
provider_slug: axuall
slug: axuall-domain-security
source_filename: axuall-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: axuall.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 20:34:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: axuall.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.axuall.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 00:26:14 2027 GMT\n  hsts: null\ndomains:\n- domain: axuall.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/axuall/security/axuall-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Data
- Credentialing
- Artificial Intelligence
---
