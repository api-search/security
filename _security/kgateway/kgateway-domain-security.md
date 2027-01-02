---
api_specs:
- filename: kgateway-aibackend-api-openapi.yml
  format: yaml
  label: Kgateway AIBackend API
  slug: kgateway-aibackend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kgateway/openapi/kgateway-aibackend-api-openapi.yml
- filename: kgateway-backend-api-openapi.yml
  format: yaml
  label: Kgateway Backend API
  slug: kgateway-backend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kgateway/openapi/kgateway-backend-api-openapi.yml
- filename: kgateway-directresponse-api-openapi.yml
  format: yaml
  label: Kgateway DirectResponse API
  slug: kgateway-directresponse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kgateway/openapi/kgateway-directresponse-api-openapi.yml
- filename: kgateway-gatewayextension-api-openapi.yml
  format: yaml
  label: Kgateway GatewayExtension API
  slug: kgateway-gatewayextension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kgateway/openapi/kgateway-gatewayextension-api-openapi.yml
- filename: kgateway-gatewayparameters-api-openapi.yml
  format: yaml
  label: Kgateway GatewayParameters API
  slug: kgateway-gatewayparameters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kgateway/openapi/kgateway-gatewayparameters-api-openapi.yml
- filename: kgateway-httplistenerpolicy-api-openapi.yml
  format: yaml
  label: Kgateway HTTPListenerPolicy API
  slug: kgateway-httplistenerpolicy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kgateway/openapi/kgateway-httplistenerpolicy-api-openapi.yml
- filename: kgateway-trafficpolicy-api-openapi.yml
  format: yaml
  label: Kgateway TrafficPolicy API
  slug: kgateway-trafficpolicy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kgateway/openapi/kgateway-trafficpolicy-api-openapi.yml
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
  domain: kgateway.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: default.svc
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 13:39:30 2027 GMT
  host: kgateway.dev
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
- host: kubernetes.default.svc
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kgateway Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kgateway, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Kgateway
provider_slug: kgateway
slug: kgateway-domain-security
source_filename: kgateway-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kgateway.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:39:30 2027 GMT\n  hsts: false\n- host: kubernetes.default.svc\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: kgateway.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: default.svc\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kgateway/security/kgateway-domain-security.yml
summary_line: TLSv1.3
tags:
- Gateways
- API Gateway
---
