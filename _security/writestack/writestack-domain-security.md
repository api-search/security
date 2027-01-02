---
api_specs:
- filename: writestack-access-groups-api-openapi.yml
  format: yaml
  label: WriteStack Access Groups API
  slug: writestack-access-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-access-groups-api-openapi.yml
- filename: writestack-api-keys-api-openapi.yml
  format: yaml
  label: WriteStack API Keys API
  slug: writestack-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-api-keys-api-openapi.yml
- filename: writestack-billing-api-openapi.yml
  format: yaml
  label: WriteStack Billing API
  slug: writestack-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-billing-api-openapi.yml
- filename: writestack-deployments-api-openapi.yml
  format: yaml
  label: WriteStack Deployments API
  slug: writestack-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-deployments-api-openapi.yml
- filename: writestack-domains-api-openapi.yml
  format: yaml
  label: WriteStack Domains API
  slug: writestack-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-domains-api-openapi.yml
- filename: writestack-observability-api-openapi.yml
  format: yaml
  label: WriteStack Observability API
  slug: writestack-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-observability-api-openapi.yml
- filename: writestack-projects-api-openapi.yml
  format: yaml
  label: WriteStack Projects API
  slug: writestack-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-projects-api-openapi.yml
- filename: writestack-registrar-api-openapi.yml
  format: yaml
  label: WriteStack Registrar API
  slug: writestack-registrar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-registrar-api-openapi.yml
- filename: writestack-speed-insights-api-openapi.yml
  format: yaml
  label: WriteStack Speed Insights API
  slug: writestack-speed-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-speed-insights-api-openapi.yml
- filename: writestack-user-api-openapi.yml
  format: yaml
  label: WriteStack User API
  slug: writestack-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-user-api-openapi.yml
- filename: writestack-web-api-openapi.yml
  format: yaml
  label: WriteStack Web API
  slug: writestack-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-web-api-openapi.yml
- filename: writestack-webhooks-api-openapi.yml
  format: yaml
  label: WriteStack Webhooks API
  slug: writestack-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: writestack.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - openai
hosts:
- cert_expires: Jan 24 18:12:23 2027 GMT
  host: www.writestack.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WriteStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WriteStack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WriteStack
provider_slug: writestack
slug: writestack-domain-security
source_filename: writestack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.writestack.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:12:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: writestack.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/writestack/security/writestack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Substack
- Growth
- Analytics
- Content Creation
---
