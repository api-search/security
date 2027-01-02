---
api_specs:
- filename: chnlsync-com-copper-retirement-api-openapi.yml
  format: yaml
  label: CHNLSYNC Copper Retirement API
  slug: chnlsync-com-copper-retirement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chnlsync-com/openapi/chnlsync-com-copper-retirement-api-openapi.yml
- filename: chnlsync-com-customer-agent-api-openapi.yml
  format: yaml
  label: CHNLSYNC Customer Agent API
  slug: chnlsync-com-customer-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chnlsync-com/openapi/chnlsync-com-customer-agent-api-openapi.yml
- filename: chnlsync-com-customer-api-openapi.yml
  format: yaml
  label: CHNLSYNC Customer API
  slug: chnlsync-com-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chnlsync-com/openapi/chnlsync-com-customer-api-openapi.yml
- filename: chnlsync-com-customer-bills-api-openapi.yml
  format: yaml
  label: CHNLSYNC Customer Bills API
  slug: chnlsync-com-customer-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chnlsync-com/openapi/chnlsync-com-customer-bills-api-openapi.yml
- filename: chnlsync-com-customer-decisions-api-openapi.yml
  format: yaml
  label: CHNLSYNC Customer Decisions API
  slug: chnlsync-com-customer-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chnlsync-com/openapi/chnlsync-com-customer-decisions-api-openapi.yml
- filename: chnlsync-com-customer-helpdesk-api-openapi.yml
  format: yaml
  label: CHNLSYNC Customer Helpdesk API
  slug: chnlsync-com-customer-helpdesk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chnlsync-com/openapi/chnlsync-com-customer-helpdesk-api-openapi.yml
- filename: chnlsync-com-customer-intake-api-openapi.yml
  format: yaml
  label: CHNLSYNC Customer Intake API
  slug: chnlsync-com-customer-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chnlsync-com/openapi/chnlsync-com-customer-intake-api-openapi.yml
- filename: chnlsync-com-customer-inventory-api-openapi.yml
  format: yaml
  label: CHNLSYNC Customer Inventory API
  slug: chnlsync-com-customer-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chnlsync-com/openapi/chnlsync-com-customer-inventory-api-openapi.yml
- filename: chnlsync-com-customer-outcomes-api-openapi.yml
  format: yaml
  label: CHNLSYNC Customer Outcomes API
  slug: chnlsync-com-customer-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chnlsync-com/openapi/chnlsync-com-customer-outcomes-api-openapi.yml
- filename: chnlsync-com-healthz-api-openapi.yml
  format: yaml
  label: CHNLSYNC Healthz API
  slug: chnlsync-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chnlsync-com/openapi/chnlsync-com-healthz-api-openapi.yml
- filename: chnlsync-com-inngest-api-openapi.yml
  format: yaml
  label: CHNLSYNC Inngest API
  slug: chnlsync-com-inngest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chnlsync-com/openapi/chnlsync-com-inngest-api-openapi.yml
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
  domain: chnlsync.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chnlsync.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 11:23:53 2027 GMT
  host: chnlsync.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 01:39:55 2027 GMT
  host: mcp.chnlsync.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 21 23:16:28 2027 GMT
  host: api.chnlsync.dev
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CHNLSYNC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CHNLSYNC, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CHNLSYNC
provider_slug: chnlsync-com
slug: chnlsync-com-domain-security
source_filename: chnlsync-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chnlsync.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:23:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.chnlsync.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 01:39:55 2027 GMT\n  hsts: null\n- host: api.chnlsync.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:16:28 2027 GMT\n  hsts: null\ndomains:\n- domain: chnlsync.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: chnlsync.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chnlsync-com/security/chnlsync-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Technology Brokerage
- Telecommunications
- Connectivity
- UCaaS
- CCaaS
- Cloud
- Copper Retirement
- Artificial Intelligence
---
