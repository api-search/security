---
api_specs:
- filename: express-gateway-apps-api-openapi.yml
  format: yaml
  label: Express Gateway Apps API
  slug: express-gateway-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/express-gateway/openapi/express-gateway-apps-api-openapi.yml
- filename: express-gateway-credentials-api-openapi.yml
  format: yaml
  label: Express Gateway Credentials API
  slug: express-gateway-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/express-gateway/openapi/express-gateway-credentials-api-openapi.yml
- filename: express-gateway-scopes-api-openapi.yml
  format: yaml
  label: Express Gateway Scopes API
  slug: express-gateway-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/express-gateway/openapi/express-gateway-scopes-api-openapi.yml
- filename: express-gateway-users-api-openapi.yml
  format: yaml
  label: Express Gateway Users API
  slug: express-gateway-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/express-gateway/openapi/express-gateway-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: express-gateway.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 15:26:50 2027 GMT
  host: www.express-gateway.io
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Express Gateway Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Express Gateway, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Express Gateway
provider_slug: express-gateway
slug: express-gateway-domain-security
source_filename: express-gateway-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.express-gateway.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 15:26:50 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: express-gateway.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/express-gateway/security/express-gateway-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- API Composition
- API Gateway
- BFF
- Open Source
- Microservices
- Authentication
- Node.js
- Reverse Proxy
---
