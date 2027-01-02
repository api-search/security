---
api_specs:
- filename: twtapi-com-admin-api-openapi.yml
  format: yaml
  label: twtapi-com Admin API
  slug: twtapi-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-admin-api-openapi.yml
- filename: twtapi-com-agent-api-openapi.yml
  format: yaml
  label: twtapi-com Agent API
  slug: twtapi-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-agent-api-openapi.yml
- filename: twtapi-com-auth-api-openapi.yml
  format: yaml
  label: twtapi-com Auth API
  slug: twtapi-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-auth-api-openapi.yml
- filename: twtapi-com-captcha-api-openapi.yml
  format: yaml
  label: twtapi-com Captcha API
  slug: twtapi-com-captcha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-captcha-api-openapi.yml
- filename: twtapi-com-myapi-api-openapi.yml
  format: yaml
  label: twtapi-com Myapi API
  slug: twtapi-com-myapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-myapi-api-openapi.yml
- filename: twtapi-com-payment-api-openapi.yml
  format: yaml
  label: twtapi-com Payment API
  slug: twtapi-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-payment-api-openapi.yml
- filename: twtapi-com-twitter-api-openapi.yml
  format: yaml
  label: twtapi-com Twitter API
  slug: twtapi-com-twitter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-twitter-api-openapi.yml
- filename: twtapi-com-twtapi-backend-api-openapi.yml
  format: yaml
  label: twtapi-com TwtAPI Backend API
  slug: twtapi-com-twtapi-backend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-twtapi-backend-api-openapi.yml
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
  domain: twtapi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 05:56:26 2027 GMT
  host: twtapi.com
  hsts: false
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
- cert_expires: Feb  9 05:56:26 2027 GMT
  host: www.twtapi.com
  hsts: false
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
- cert_expires: Feb  9 05:56:26 2027 GMT
  host: api.twtapi.com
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
name: twtapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for twtapi-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: twtapi-com
provider_slug: twtapi-com
slug: twtapi-com-domain-security
source_filename: twtapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: twtapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 05:56:26 2027 GMT\n  hsts: false\n- host: www.twtapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 05:56:26 2027 GMT\n  hsts: false\n- host: api.twtapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 05:56:26 2027 GMT\n  hsts: null\ndomains:\n- domain: twtapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/twtapi-com/security/twtapi-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Twitter
- X
- Data
- Search
- Monitoring
- Artificial Intelligence
---
