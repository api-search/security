---
api_specs:
- filename: traefik-mesh-configuration-api-openapi.yml
  format: yaml
  label: Traefik Mesh Configuration API
  slug: traefik-mesh-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traefik-mesh/openapi/traefik-mesh-configuration-api-openapi.yml
- filename: traefik-mesh-status-api-openapi.yml
  format: yaml
  label: Traefik Mesh Status API
  slug: traefik-mesh-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traefik-mesh/openapi/traefik-mesh-status-api-openapi.yml
- filename: traefik-mesh-topology-api-openapi.yml
  format: yaml
  label: Traefik Mesh Topology API
  slug: traefik-mesh-topology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traefik-mesh/openapi/traefik-mesh-topology-api-openapi.yml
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
  domain: traefik.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  9 06:05:00 2027 GMT
  host: traefik.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 06:05:00 2027 GMT
  host: doc.traefik.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Traefik Mesh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Traefik Mesh, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Traefik Mesh
provider_slug: traefik-mesh
slug: traefik-mesh-domain-security
source_filename: traefik-mesh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: traefik.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 06:05:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: doc.traefik.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 06:05:00 2027 GMT\n  hsts: false\ndomains:\n- domain: traefik.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traefik-mesh/security/traefik-mesh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Kubernetes
- Service Mesh
- Open Source
- SMI
- Traffic Management
- Dormant
- Unmaintained
---
