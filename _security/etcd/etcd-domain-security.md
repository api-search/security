---
api_specs:
- filename: etcd-auth-api-openapi.yml
  format: yaml
  label: Etcd Auth API
  slug: etcd-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etcd/openapi/etcd-auth-api-openapi.yml
- filename: etcd-cluster-api-openapi.yml
  format: yaml
  label: Etcd Cluster API
  slug: etcd-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etcd/openapi/etcd-cluster-api-openapi.yml
- filename: etcd-kv-api-openapi.yml
  format: yaml
  label: Etcd KV API
  slug: etcd-kv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etcd/openapi/etcd-kv-api-openapi.yml
- filename: etcd-lease-api-openapi.yml
  format: yaml
  label: Etcd Lease API
  slug: etcd-lease-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etcd/openapi/etcd-lease-api-openapi.yml
- filename: etcd-maintenance-api-openapi.yml
  format: yaml
  label: Etcd Maintenance API
  slug: etcd-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etcd/openapi/etcd-maintenance-api-openapi.yml
- filename: etcd-watch-api-openapi.yml
  format: yaml
  label: Etcd Watch API
  slug: etcd-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/etcd/openapi/etcd-watch-api-openapi.yml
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
  domain: etcd.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 01:33:47 2027 GMT
  host: etcd.io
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
name: Etcd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Etcd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Etcd
provider_slug: etcd
slug: etcd-domain-security
source_filename: etcd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: etcd.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 01:33:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: etcd.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/etcd/security/etcd-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cloud-Native
- Consensus
- Distributed Systems
- Graduated
- Key-Value Store
- Kubernetes
---
