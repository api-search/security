---
api_specs:
- filename: contour-gateway-api-openapi.yml
  format: yaml
  label: Contour Gateway API
  slug: contour-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contour/openapi/contour-gateway-api-openapi.yml
- filename: contour-gatewayclass-api-openapi.yml
  format: yaml
  label: Contour GatewayClass API
  slug: contour-gatewayclass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contour/openapi/contour-gatewayclass-api-openapi.yml
- filename: contour-httpproxy-api-openapi.yml
  format: yaml
  label: Contour HTTPProxy API
  slug: contour-httpproxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contour/openapi/contour-httpproxy-api-openapi.yml
- filename: contour-httproute-api-openapi.yml
  format: yaml
  label: Contour HTTPRoute API
  slug: contour-httproute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contour/openapi/contour-httproute-api-openapi.yml
- filename: contour-tlscertificatedelegation-api-openapi.yml
  format: yaml
  label: Contour TLSCertificateDelegation API
  slug: contour-tlscertificatedelegation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contour/openapi/contour-tlscertificatedelegation-api-openapi.yml
- filename: contour-tlsroute-api-openapi.yml
  format: yaml
  label: Contour TLSRoute API
  slug: contour-tlsroute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contour/openapi/contour-tlsroute-api-openapi.yml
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
  domain: projectcontour.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 22 00:54:42 2027 GMT
  host: projectcontour.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Contour Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Contour, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Contour
provider_slug: contour
slug: contour-domain-security
source_filename: contour-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: projectcontour.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 00:54:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: projectcontour.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contour/security/contour-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Envoy
- Ingress Controller
- Kubernetes
- Networking
- Proxy
---
