---
api_specs:
- filename: deno-apps-api-openapi.yml
  format: yaml
  label: Deno Apps API
  slug: deno-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deno/openapi/deno-apps-api-openapi.yml
- filename: deno-deployments-api-openapi.yml
  format: yaml
  label: Deno Deployments API
  slug: deno-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deno/openapi/deno-deployments-api-openapi.yml
- filename: deno-domains-api-openapi.yml
  format: yaml
  label: Deno Domains API
  slug: deno-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deno/openapi/deno-domains-api-openapi.yml
- filename: deno-kv-databases-api-openapi.yml
  format: yaml
  label: Deno KV Databases API
  slug: deno-kv-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deno/openapi/deno-kv-databases-api-openapi.yml
- filename: deno-logs-api-openapi.yml
  format: yaml
  label: Deno Logs API
  slug: deno-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deno/openapi/deno-logs-api-openapi.yml
- filename: deno-organizations-api-openapi.yml
  format: yaml
  label: Deno Organizations API
  slug: deno-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deno/openapi/deno-organizations-api-openapi.yml
- filename: deno-projects-api-openapi.yml
  format: yaml
  label: Deno Projects API
  slug: deno-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deno/openapi/deno-projects-api-openapi.yml
- filename: deno-revisions-api-openapi.yml
  format: yaml
  label: Deno Revisions API
  slug: deno-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deno/openapi/deno-revisions-api-openapi.yml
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
  domain: deno.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - slack
  - stripe
hosts:
- cert_expires: Feb 20 01:55:42 2027 GMT
  host: deno.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 14 23:59:59 2027 GMT
  host: dash.deno.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 21:40:18 2027 GMT
  host: docs.deno.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Deno Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deno, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Deno
provider_slug: deno
slug: deno-domain-security
source_filename: deno-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deno.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 01:55:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dash.deno.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: null\n- host: docs.deno.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 21:40:18 2027 GMT\n  hsts: false\ndomains:\n- domain: deno.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - slack\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deno/security/deno-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Deployment
- Edge
- JavaScript
- Runtime
- Serverless
- TypeScript
---
