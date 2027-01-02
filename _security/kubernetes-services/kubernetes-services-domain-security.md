---
api_specs:
- filename: kubernetes-services-endpointslices-api-openapi.yml
  format: yaml
  label: Kubernetes Services EndpointSlices API
  slug: kubernetes-services-endpointslices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes-services/openapi/kubernetes-services-endpointslices-api-openapi.yml
- filename: kubernetes-services-gateway-api-openapi.yml
  format: yaml
  label: Kubernetes Services Gateway API
  slug: kubernetes-services-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes-services/openapi/kubernetes-services-gateway-api-openapi.yml
- filename: kubernetes-services-gatewayclass-api-openapi.yml
  format: yaml
  label: Kubernetes Services GatewayClass API
  slug: kubernetes-services-gatewayclass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes-services/openapi/kubernetes-services-gatewayclass-api-openapi.yml
- filename: kubernetes-services-grpcroute-api-openapi.yml
  format: yaml
  label: Kubernetes Services GRPCRoute API
  slug: kubernetes-services-grpcroute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes-services/openapi/kubernetes-services-grpcroute-api-openapi.yml
- filename: kubernetes-services-httproute-api-openapi.yml
  format: yaml
  label: Kubernetes Services HTTPRoute API
  slug: kubernetes-services-httproute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes-services/openapi/kubernetes-services-httproute-api-openapi.yml
- filename: kubernetes-services-ingress-api-openapi.yml
  format: yaml
  label: Kubernetes Services Ingress API
  slug: kubernetes-services-ingress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes-services/openapi/kubernetes-services-ingress-api-openapi.yml
- filename: kubernetes-services-ingressclass-api-openapi.yml
  format: yaml
  label: Kubernetes Services IngressClass API
  slug: kubernetes-services-ingressclass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes-services/openapi/kubernetes-services-ingressclass-api-openapi.yml
- filename: kubernetes-services-ingressstatus-api-openapi.yml
  format: yaml
  label: Kubernetes Services IngressStatus API
  slug: kubernetes-services-ingressstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes-services/openapi/kubernetes-services-ingressstatus-api-openapi.yml
- filename: kubernetes-services-namespaces-api-openapi.yml
  format: yaml
  label: Kubernetes Services Namespaces API
  slug: kubernetes-services-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes-services/openapi/kubernetes-services-namespaces-api-openapi.yml
- filename: kubernetes-services-services-api-openapi.yml
  format: yaml
  label: Kubernetes Services API
  slug: kubernetes-services-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes-services/openapi/kubernetes-services-services-api-openapi.yml
- filename: kubernetes-services-network-policy-api-openapi.yml
  format: yaml
  label: Kubernetes Services Network Policy API
  slug: kubernetes-services-network-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes-services/openapi/kubernetes-services-network-policy-api-openapi.yml
- filename: kubernetes-services-service-status-api-openapi.yml
  format: yaml
  label: Kubernetes Services Service Status API
  slug: kubernetes-services-service-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubernetes-services/openapi/kubernetes-services-service-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kubernetes.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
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
- cert_expires: Mar 10 13:33:50 2027 GMT
  host: kubernetes.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: kubernetes.default.svc
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kubernetes Services Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kubernetes Services, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Kubernetes Services
provider_slug: kubernetes-services
slug: kubernetes-services-domain-security
source_filename: kubernetes-services-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kubernetes.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 13:33:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: kubernetes.default.svc\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: kubernetes.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: default.svc\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kubernetes-services/security/kubernetes-services-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Container Orchestration
- Kubernetes
- Load Balancing
- Networking
- Service Discovery
---
