---
api_specs:
- filename: consul-acl-api-openapi.yml
  format: yaml
  label: HashiCorp Consul ACL API
  slug: consul-acl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-acl-api-openapi.yml
- filename: consul-agent-api-openapi.yml
  format: yaml
  label: HashiCorp Consul Agent API
  slug: consul-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-agent-api-openapi.yml
- filename: consul-catalog-api-openapi.yml
  format: yaml
  label: HashiCorp Consul Catalog API
  slug: consul-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-catalog-api-openapi.yml
- filename: consul-config-entries-api-openapi.yml
  format: yaml
  label: HashiCorp Consul Config Entries API
  slug: consul-config-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-config-entries-api-openapi.yml
- filename: consul-connect-api-openapi.yml
  format: yaml
  label: HashiCorp Consul Connect API
  slug: consul-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-connect-api-openapi.yml
- filename: consul-coordinates-api-openapi.yml
  format: yaml
  label: HashiCorp Consul Coordinates API
  slug: consul-coordinates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-coordinates-api-openapi.yml
- filename: consul-events-api-openapi.yml
  format: yaml
  label: HashiCorp Consul Events API
  slug: consul-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-events-api-openapi.yml
- filename: consul-health-api-openapi.yml
  format: yaml
  label: HashiCorp Consul Health API
  slug: consul-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-health-api-openapi.yml
- filename: consul-kv-store-api-openapi.yml
  format: yaml
  label: HashiCorp Consul KV Store API
  slug: consul-kv-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-kv-store-api-openapi.yml
- filename: consul-operator-api-openapi.yml
  format: yaml
  label: HashiCorp Consul Operator API
  slug: consul-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-operator-api-openapi.yml
- filename: consul-sessions-api-openapi.yml
  format: yaml
  label: HashiCorp Consul Sessions API
  slug: consul-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-sessions-api-openapi.yml
- filename: consul-snapshot-api-openapi.yml
  format: yaml
  label: HashiCorp Consul Snapshot API
  slug: consul-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-snapshot-api-openapi.yml
- filename: consul-status-api-openapi.yml
  format: yaml
  label: HashiCorp Consul Status API
  slug: consul-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-status-api-openapi.yml
- filename: consul-transaction-api-openapi.yml
  format: yaml
  label: HashiCorp Consul Transaction API
  slug: consul-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/consul/openapi/consul-transaction-api-openapi.yml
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
  domain: consul.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hashicorp.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - dropbox
  - google
  - stripe
  - twilio
hosts:
- cert_expires: Mar  7 15:32:48 2027 GMT
  host: www.consul.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 09:36:01 2027 GMT
  host: developer.hashicorp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HashiCorp Consul Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HashiCorp Consul, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HashiCorp Consul
provider_slug: consul
slug: consul-domain-security
source_filename: consul-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.consul.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 15:32:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.hashicorp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:36:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: consul.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: hashicorp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n\
  \  - docusign\n  - dropbox\n  - google\n  - stripe\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/consul/security/consul-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ACL
- Configuration
- Health Checks
- Key-Value Store
- Multi-Datacenter
- Open Source
- Service Discovery
- Service Mesh
---
