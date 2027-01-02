---
api_specs:
- filename: linkerd-discovery-api-openapi.yml
  format: yaml
  label: Linkerd Discovery API
  slug: linkerd-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkerd/openapi/linkerd-discovery-api-openapi.yml
- filename: linkerd-edges-api-openapi.yml
  format: yaml
  label: Linkerd Edges API
  slug: linkerd-edges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkerd/openapi/linkerd-edges-api-openapi.yml
- filename: linkerd-gateways-api-openapi.yml
  format: yaml
  label: Linkerd Gateways API
  slug: linkerd-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkerd/openapi/linkerd-gateways-api-openapi.yml
- filename: linkerd-health-api-openapi.yml
  format: yaml
  label: Linkerd Health API
  slug: linkerd-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkerd/openapi/linkerd-health-api-openapi.yml
- filename: linkerd-lifecycle-api-openapi.yml
  format: yaml
  label: Linkerd Lifecycle API
  slug: linkerd-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkerd/openapi/linkerd-lifecycle-api-openapi.yml
- filename: linkerd-metrics-api-openapi.yml
  format: yaml
  label: Linkerd Metrics API
  slug: linkerd-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkerd/openapi/linkerd-metrics-api-openapi.yml
- filename: linkerd-routes-api-openapi.yml
  format: yaml
  label: Linkerd Routes API
  slug: linkerd-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkerd/openapi/linkerd-routes-api-openapi.yml
- filename: linkerd-statistics-api-openapi.yml
  format: yaml
  label: Linkerd Statistics API
  slug: linkerd-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkerd/openapi/linkerd-statistics-api-openapi.yml
- filename: linkerd-tap-api-openapi.yml
  format: yaml
  label: Linkerd Tap API
  slug: linkerd-tap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkerd/openapi/linkerd-tap-api-openapi.yml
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
  domain: linkerd.io
  mta_sts: false
  mx: 3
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
- cert_expires: Jan 26 14:45:28 2027 GMT
  host: linkerd.io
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
- host: metrics-api.linkerd-viz.svc.cluster.local
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Linkerd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Linkerd, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Linkerd
provider_slug: linkerd
slug: linkerd-domain-security
source_filename: linkerd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: linkerd.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 14:45:28 2027 GMT\n  hsts: false\n- host: kubernetes.default.svc\n  https_record:\n    present: false\n  https: false\n- host: metrics-api.linkerd-viz.svc.cluster.local\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: linkerd.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: default.svc\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linkerd/security/linkerd-domain-security.yml
summary_line: TLSv1.3
tags:
- Kubernetes
- mTLS
- Observability
- Security
- Service Mesh
- Cloud-Native
- CNCF
- Graduated
---
