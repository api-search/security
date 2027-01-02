---
api_specs:
- filename: moveworks-authentication-api-openapi.yml
  format: yaml
  label: Moveworks Authentication API
  slug: moveworks-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-authentication-api-openapi.yml
- filename: moveworks-conversations-api-openapi.yml
  format: yaml
  label: Moveworks Conversations API
  slug: moveworks-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-conversations-api-openapi.yml
- filename: moveworks-deprecated-api-openapi.yml
  format: yaml
  label: Moveworks Deprecated API
  slug: moveworks-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-deprecated-api-openapi.yml
- filename: moveworks-events-api-openapi.yml
  format: yaml
  label: Moveworks Events API
  slug: moveworks-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-events-api-openapi.yml
- filename: moveworks-messages-api-openapi.yml
  format: yaml
  label: Moveworks Messages API
  slug: moveworks-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-messages-api-openapi.yml
- filename: moveworks-responses-api-openapi.yml
  format: yaml
  label: Moveworks Responses API
  slug: moveworks-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-responses-api-openapi.yml
- filename: moveworks-smartforms-api-openapi.yml
  format: yaml
  label: Moveworks Smart Forms API
  slug: moveworks-smartforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-smartforms-api-openapi.yml
- filename: moveworks-webhooks-api-openapi.yml
  format: yaml
  label: Moveworks Webhooks API
  slug: moveworks-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-webhooks-api-openapi.yml
- filename: moveworks-articles-api-openapi.yml
  format: yaml
  label: Moveworks Articles API
  slug: moveworks-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-articles-api-openapi.yml
- filename: moveworks-files-api-openapi.yml
  format: yaml
  label: Moveworks Files API
  slug: moveworks-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-files-api-openapi.yml
- filename: moveworks-groups-api-openapi.yml
  format: yaml
  label: Moveworks Groups API
  slug: moveworks-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-groups-api-openapi.yml
- filename: moveworks-interactions-api-openapi.yml
  format: yaml
  label: Moveworks Interactions API
  slug: moveworks-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-interactions-api-openapi.yml
- filename: moveworks-plugin-calls-api-openapi.yml
  format: yaml
  label: Moveworks Plugin Calls API
  slug: moveworks-plugin-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-plugin-calls-api-openapi.yml
- filename: moveworks-plugin-resources-api-openapi.yml
  format: yaml
  label: Moveworks Plugin Resources API
  slug: moveworks-plugin-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-plugin-resources-api-openapi.yml
- filename: moveworks-records-api-openapi.yml
  format: yaml
  label: Moveworks Records API
  slug: moveworks-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-records-api-openapi.yml
- filename: moveworks-users-api-openapi.yml
  format: yaml
  label: Moveworks Users API
  slug: moveworks-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moveworks/openapi/moveworks-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:caadns@moveworks.ai"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: moveworks.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - cisco
  - google
  - zoom
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:caadns@moveworks.ai"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: moveworks.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - notion
  - postman
  - zoom
hosts:
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: www.moveworks.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 20:54:34 2027 GMT
  host: docs.moveworks.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.moveworks.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Moveworks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moveworks, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Moveworks
provider_slug: moveworks
slug: moveworks-domain-security
source_filename: moveworks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.moveworks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: docs.moveworks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 20:54:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.moveworks.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: moveworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:caadns@moveworks.ai\"\n  - 0 issue \"amazon.com\"\n  - 0 issue\
  \ \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - cisco\n  - google\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: moveworks.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:caadns@moveworks.ai\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - notion\n  - postman\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moveworks/security/moveworks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- AI Assistant
- Enterprise Automation
- Conversational AI
- Employee Experience
- ITSM
- Enterprise Search
---
