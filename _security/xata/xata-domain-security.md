---
api_specs:
- filename: xata-api-keys-api-openapi.yml
  format: yaml
  label: Xata API Keys API
  slug: xata-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xata/openapi/xata-api-keys-api-openapi.yml
- filename: xata-billing-api-openapi.yml
  format: yaml
  label: Xata Billing API
  slug: xata-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xata/openapi/xata-billing-api-openapi.yml
- filename: xata-branches-api-openapi.yml
  format: yaml
  label: Xata Branches API
  slug: xata-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xata/openapi/xata-branches-api-openapi.yml
- filename: xata-gateway-api-openapi.yml
  format: yaml
  label: Xata Gateway API
  slug: xata-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xata/openapi/xata-gateway-api-openapi.yml
- filename: xata-github-app-api-openapi.yml
  format: yaml
  label: Xata GitHub App API
  slug: xata-github-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xata/openapi/xata-github-app-api-openapi.yml
- filename: xata-logs-api-openapi.yml
  format: yaml
  label: Xata Logs API
  slug: xata-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xata/openapi/xata-logs-api-openapi.yml
- filename: xata-marketplace-api-openapi.yml
  format: yaml
  label: Xata Marketplace API
  slug: xata-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xata/openapi/xata-marketplace-api-openapi.yml
- filename: xata-metrics-api-openapi.yml
  format: yaml
  label: Xata Metrics API
  slug: xata-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xata/openapi/xata-metrics-api-openapi.yml
- filename: xata-organizations-api-openapi.yml
  format: yaml
  label: Xata Organizations API
  slug: xata-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xata/openapi/xata-organizations-api-openapi.yml
- filename: xata-projects-api-openapi.yml
  format: yaml
  label: Xata Projects API
  slug: xata-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xata/openapi/xata-projects-api-openapi.yml
- filename: xata-projects-webhooks-api-openapi.yml
  format: yaml
  label: Xata Projects Webhooks API
  slug: xata-projects-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xata/openapi/xata-projects-webhooks-api-openapi.yml
- filename: xata-webhooks-api-openapi.yml
  format: yaml
  label: Xata Webhooks API
  slug: xata-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xata/openapi/xata-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@xata.io"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xata.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: xata.tech
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 11 19:06:56 2027 GMT
  host: xata.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 04:44:09 2027 GMT
  host: api.xata.tech
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Xata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xata, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Xata
provider_slug: xata
slug: xata-domain-security
source_filename: xata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xata.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 19:06:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.xata.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 04:44:09 2027 GMT\n  hsts: null\ndomains:\n- domain: xata.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@xata.io\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n  \
  \  checked: '2026-12-17'\n    published: false\n- domain: xata.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xata/security/xata-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- PostgreSQL
- Serverless
- Developer Tools
- Branching
- AI Agents
---
