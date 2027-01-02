---
api_specs:
- filename: interlink-create-api-openapi.yml
  format: yaml
  label: Interlink Create API
  slug: interlink-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-create-api-openapi.yml
- filename: interlink-createpodgroup-api-openapi.yml
  format: yaml
  label: Interlink Create Pod Group API
  slug: interlink-createpodgroup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-createpodgroup-api-openapi.yml
- filename: interlink-delete-api-openapi.yml
  format: yaml
  label: Interlink Delete API
  slug: interlink-delete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-delete-api-openapi.yml
- filename: interlink-getlogs-api-openapi.yml
  format: yaml
  label: Interlink Get Logs API
  slug: interlink-getlogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-getlogs-api-openapi.yml
- filename: interlink-pinglink-api-openapi.yml
  format: yaml
  label: Interlink Pinglink API
  slug: interlink-pinglink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-pinglink-api-openapi.yml
- filename: interlink-status-api-openapi.yml
  format: yaml
  label: Interlink Status API
  slug: interlink-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: interlink-project.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 04:04:04 2027 GMT
  host: interlink-project.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.interlink-project.dev
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Interlink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Interlink, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Interlink
provider_slug: interlink
slug: interlink-domain-security
source_filename: interlink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: interlink-project.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 04:04:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.interlink-project.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: interlink-project.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/interlink/security/interlink-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- HPC
- Kubernetes
- Multi-Cluster
- Networking
- Virtual Kubelet
---
