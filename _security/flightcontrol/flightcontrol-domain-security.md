---
api_specs:
- filename: flightcontrol-cloudfront-api-openapi.yml
  format: yaml
  label: Flightcontrol CloudFront API
  slug: flightcontrol-cloudfront-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightcontrol/openapi/flightcontrol-cloudfront-api-openapi.yml
- filename: flightcontrol-deploy-hooks-api-openapi.yml
  format: yaml
  label: Flightcontrol Deploy Hooks API
  slug: flightcontrol-deploy-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightcontrol/openapi/flightcontrol-deploy-hooks-api-openapi.yml
- filename: flightcontrol-deployments-api-openapi.yml
  format: yaml
  label: Flightcontrol Deployments API
  slug: flightcontrol-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightcontrol/openapi/flightcontrol-deployments-api-openapi.yml
- filename: flightcontrol-environment-variables-api-openapi.yml
  format: yaml
  label: Flightcontrol Environment Variables API
  slug: flightcontrol-environment-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightcontrol/openapi/flightcontrol-environment-variables-api-openapi.yml
- filename: flightcontrol-environments-api-openapi.yml
  format: yaml
  label: Flightcontrol Environments API
  slug: flightcontrol-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightcontrol/openapi/flightcontrol-environments-api-openapi.yml
- filename: flightcontrol-services-api-openapi.yml
  format: yaml
  label: Flightcontrol Services API
  slug: flightcontrol-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightcontrol/openapi/flightcontrol-services-api-openapi.yml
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
  domain: flightcontrol.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - openai
hosts:
- cert_expires: May 17 23:59:59 2027 GMT
  host: www.flightcontrol.dev
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: app.flightcontrol.dev
  hsts: true
  hsts_max_age: 631138519
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: api.flightcontrol.dev
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Flightcontrol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flightcontrol, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Flightcontrol
provider_slug: flightcontrol
slug: flightcontrol-domain-security
source_filename: flightcontrol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flightcontrol.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: false\n- host: app.flightcontrol.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 631138519\n- host: api.flightcontrol.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: flightcontrol.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n\
  \  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flightcontrol/security/flightcontrol-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Deployment
- Amazon Web Services
- Platform-as-a-Service
- Infrastructure
- DevOps
---
