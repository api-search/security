---
api_specs:
- filename: chaos-mesh-archives-api-openapi.yml
  format: yaml
  label: Chaos Mesh Archives API
  slug: chaos-mesh-archives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaos-mesh/openapi/chaos-mesh-archives-api-openapi.yml
- filename: chaos-mesh-common-api-openapi.yml
  format: yaml
  label: Chaos Mesh Common API
  slug: chaos-mesh-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaos-mesh/openapi/chaos-mesh-common-api-openapi.yml
- filename: chaos-mesh-events-api-openapi.yml
  format: yaml
  label: Chaos Mesh Events API
  slug: chaos-mesh-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaos-mesh/openapi/chaos-mesh-events-api-openapi.yml
- filename: chaos-mesh-experiments-api-openapi.yml
  format: yaml
  label: Chaos Mesh Experiments API
  slug: chaos-mesh-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaos-mesh/openapi/chaos-mesh-experiments-api-openapi.yml
- filename: chaos-mesh-schedules-api-openapi.yml
  format: yaml
  label: Chaos Mesh Schedules API
  slug: chaos-mesh-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaos-mesh/openapi/chaos-mesh-schedules-api-openapi.yml
- filename: chaos-mesh-templates-api-openapi.yml
  format: yaml
  label: Chaos Mesh Templates API
  slug: chaos-mesh-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaos-mesh/openapi/chaos-mesh-templates-api-openapi.yml
- filename: chaos-mesh-workflows-api-openapi.yml
  format: yaml
  label: Chaos Mesh Workflows API
  slug: chaos-mesh-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaos-mesh/openapi/chaos-mesh-workflows-api-openapi.yml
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
  domain: chaos-mesh.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 25 00:08:51 2027 GMT
  host: chaos-mesh.org
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Chaos Mesh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chaos Mesh, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Chaos Mesh
provider_slug: chaos-mesh
slug: chaos-mesh-domain-security
source_filename: chaos-mesh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chaos-mesh.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 00:08:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: chaos-mesh.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chaos-mesh/security/chaos-mesh-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Chaos Engineering
- Cloud-Native
- CNCF
- Kubernetes
- Observability
- Open Source
- Reliability
- Resilience
- Testing
---
