---
api_specs:
- filename: freshservice-agents-api-openapi.yml
  format: yaml
  label: Freshservice Agents API
  slug: freshservice-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshservice/openapi/freshservice-agents-api-openapi.yml
- filename: freshservice-assets-api-openapi.yml
  format: yaml
  label: Freshservice Assets API
  slug: freshservice-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshservice/openapi/freshservice-assets-api-openapi.yml
- filename: freshservice-changes-api-openapi.yml
  format: yaml
  label: Freshservice Changes API
  slug: freshservice-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshservice/openapi/freshservice-changes-api-openapi.yml
- filename: freshservice-groups-api-openapi.yml
  format: yaml
  label: Freshservice Groups API
  slug: freshservice-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshservice/openapi/freshservice-groups-api-openapi.yml
- filename: freshservice-problems-api-openapi.yml
  format: yaml
  label: Freshservice Problems API
  slug: freshservice-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshservice/openapi/freshservice-problems-api-openapi.yml
- filename: freshservice-releases-api-openapi.yml
  format: yaml
  label: Freshservice Releases API
  slug: freshservice-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshservice/openapi/freshservice-releases-api-openapi.yml
- filename: freshservice-requesters-api-openapi.yml
  format: yaml
  label: Freshservice Requesters API
  slug: freshservice-requesters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshservice/openapi/freshservice-requesters-api-openapi.yml
- filename: freshservice-tickets-api-openapi.yml
  format: yaml
  label: Freshservice Tickets API
  slug: freshservice-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshservice/openapi/freshservice-tickets-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: freshworks.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
  - twilio
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: freshservice.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Feb 16 08:48:43 2027 GMT
  host: www.freshworks.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: api.freshservice.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: <domain>.freshservice.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Freshservice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freshservice, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Freshservice
provider_slug: freshservice
slug: freshservice-domain-security
source_filename: freshservice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.freshworks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:48:43 2027 GMT\n  hsts: null\n- host: api.freshservice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: <domain>.freshservice.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: freshworks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  - twilio\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n  \
  \  checked: '2026-12-17'\n    published: false\n- domain: freshservice.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freshservice/security/freshservice-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ITSM
- Help Desk
- Ticketing
- Asset Management
- Change Management
- Freshworks
---
