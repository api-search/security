---
api_specs:
- filename: istio-telemetry-api-openapi.yml
  format: yaml
  label: Istio Telemetry API
  slug: telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istio/openapi/istio-telemetry-api-openapi.yml
- filename: istio-authorizationpolicy-api-openapi.yml
  format: yaml
  label: Istio AuthorizationPolicy API
  slug: istio-authorizationpolicy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istio/openapi/istio-authorizationpolicy-api-openapi.yml
- filename: istio-destinationrule-api-openapi.yml
  format: yaml
  label: Istio DestinationRule API
  slug: istio-destinationrule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istio/openapi/istio-destinationrule-api-openapi.yml
- filename: istio-gateway-api-openapi.yml
  format: yaml
  label: Istio Gateway API
  slug: istio-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istio/openapi/istio-gateway-api-openapi.yml
- filename: istio-peerauthentication-api-openapi.yml
  format: yaml
  label: Istio PeerAuthentication API
  slug: istio-peerauthentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istio/openapi/istio-peerauthentication-api-openapi.yml
- filename: istio-requestauthentication-api-openapi.yml
  format: yaml
  label: Istio RequestAuthentication API
  slug: istio-requestauthentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istio/openapi/istio-requestauthentication-api-openapi.yml
- filename: istio-serviceentry-api-openapi.yml
  format: yaml
  label: Istio ServiceEntry API
  slug: istio-serviceentry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istio/openapi/istio-serviceentry-api-openapi.yml
- filename: istio-sidecar-api-openapi.yml
  format: yaml
  label: Istio Sidecar API
  slug: istio-sidecar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istio/openapi/istio-sidecar-api-openapi.yml
- filename: istio-virtualservice-api-openapi.yml
  format: yaml
  label: Istio VirtualService API
  slug: istio-virtualservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istio/openapi/istio-virtualservice-api-openapi.yml
- filename: istio-wasmplugin-api-openapi.yml
  format: yaml
  label: Istio WasmPlugin API
  slug: istio-wasmplugin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istio/openapi/istio-wasmplugin-api-openapi.yml
- filename: istio-workloadentry-api-openapi.yml
  format: yaml
  label: Istio WorkloadEntry API
  slug: istio-workloadentry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istio/openapi/istio-workloadentry-api-openapi.yml
- filename: istio-workloadgroup-api-openapi.yml
  format: yaml
  label: Istio WorkloadGroup API
  slug: istio-workloadgroup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/istio/openapi/istio-workloadgroup-api-openapi.yml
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
  domain: istio.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 01:43:53 2027 GMT
  host: istio.io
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
name: Istio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Istio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Istio
provider_slug: istio
slug: istio-domain-security
source_filename: istio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: istio.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 01:43:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: istio.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/istio/security/istio-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Istio
- CNCF
- Kubernetes
- Microservices
- Open Source
- Service Mesh
- Cloud-Native
- Graduated
---
