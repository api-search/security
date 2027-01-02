---
api_specs:
- filename: timescale-analytics-api-openapi.yml
  format: yaml
  label: Timescale Analytics API
  slug: timescale-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-analytics-api-openapi.yml
- filename: timescale-auth-api-openapi.yml
  format: yaml
  label: Timescale Auth API
  slug: timescale-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-auth-api-openapi.yml
- filename: timescale-feedback-api-openapi.yml
  format: yaml
  label: Timescale Feedback API
  slug: timescale-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-feedback-api-openapi.yml
- filename: timescale-health-api-openapi.yml
  format: yaml
  label: Timescale Health API
  slug: timescale-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-health-api-openapi.yml
- filename: timescale-invites-api-openapi.yml
  format: yaml
  label: Timescale Invites API
  slug: timescale-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-invites-api-openapi.yml
- filename: timescale-pricing-api-openapi.yml
  format: yaml
  label: Timescale Pricing API
  slug: timescale-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-pricing-api-openapi.yml
- filename: timescale-projects-api-openapi.yml
  format: yaml
  label: Timescale Projects API
  slug: timescale-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-projects-api-openapi.yml
- filename: timescale-read-replica-sets-api-openapi.yml
  format: yaml
  label: Timescale Read Replica Sets API
  slug: timescale-read-replica-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-read-replica-sets-api-openapi.yml
- filename: timescale-services-api-openapi.yml
  format: yaml
  label: Timescale Services API
  slug: timescale-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-services-api-openapi.yml
- filename: timescale-spaces-api-openapi.yml
  format: yaml
  label: Timescale Spaces API
  slug: timescale-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-spaces-api-openapi.yml
- filename: timescale-vpcs-api-openapi.yml
  format: yaml
  label: Timescale VP Cs API
  slug: timescale-vpcs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-vpcs-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tigerdata.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ghost.build
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 00:13:54 2027 GMT
  host: www.tigerdata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 11:03:31 2027 GMT
  host: mcp.tigerdata.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 08:57:55 2027 GMT
  host: api.ghost.build
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Timescale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Timescale, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Timescale
provider_slug: timescale
slug: timescale-domain-security
source_filename: timescale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tigerdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 00:13:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.tigerdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 11:03:31 2027 GMT\n  hsts: null\n- host: api.ghost.build\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 08:57:55 2027 GMT\n  hsts: null\ndomains:\n- domain: tigerdata.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ghost.build\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/timescale/security/timescale-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Database
- PostgreSQL
- Time Series
- Analytics
- Cloud Infrastructure
- Data Platform
- Vector Search
- Developer Tools
- Open Source
---
