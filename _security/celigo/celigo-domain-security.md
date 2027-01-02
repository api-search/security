---
api_specs:
- filename: celigo-webhook-listeners-asyncapi.yml
  format: yaml
  label: Celigo integrator.io Webhook Listeners
  slug: celigo-webhook-listeners
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/celigo/refs/heads/main/asyncapi/celigo-webhook-listeners-asyncapi.yml
- filename: celigo-connections-api-openapi.yml
  format: yaml
  label: Celigo Connections API
  slug: celigo-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-connections-api-openapi.yml
- filename: celigo-exports-api-openapi.yml
  format: yaml
  label: Celigo Exports API
  slug: celigo-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-exports-api-openapi.yml
- filename: celigo-flows-api-openapi.yml
  format: yaml
  label: Celigo Flows API
  slug: celigo-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-flows-api-openapi.yml
- filename: celigo-iclients-api-openapi.yml
  format: yaml
  label: Celigo iClients API
  slug: celigo-iclients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-iclients-api-openapi.yml
- filename: celigo-imports-api-openapi.yml
  format: yaml
  label: Celigo Imports API
  slug: celigo-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-imports-api-openapi.yml
- filename: celigo-integrations-api-openapi.yml
  format: yaml
  label: Celigo Integrations API
  slug: celigo-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-integrations-api-openapi.yml
- filename: celigo-jobs-api-openapi.yml
  format: yaml
  label: Celigo Jobs API
  slug: celigo-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-jobs-api-openapi.yml
- filename: celigo-licenses-api-openapi.yml
  format: yaml
  label: Celigo Licenses API
  slug: celigo-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-licenses-api-openapi.yml
- filename: celigo-state-api-openapi.yml
  format: yaml
  label: Celigo State API
  slug: celigo-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-state-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:security@celigo.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: celigo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - google
  - hubspot
  - microsoft
  - miro
  - openai
  - slack
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: integrator.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 14:08:35 2027 GMT
  host: celigo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 23:40:39 2027 GMT
  host: docs.celigo.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: api.integrator.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Celigo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Celigo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Celigo
provider_slug: celigo
slug: celigo-domain-security
source_filename: celigo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: celigo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 14:08:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.celigo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:40:39 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: api.integrator.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: celigo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@celigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n\
  \  - apple\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: integrator.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/celigo/security/celigo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Management
- Automation
- Data Integration
- Integration
- iPaaS
- Workflows
---
