---
api_specs:
- filename: conduktor-certificates-api-openapi.yml
  format: yaml
  label: Conduktor Certificates API
  slug: conduktor-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conduktor/openapi/conduktor-certificates-api-openapi.yml
- filename: conduktor-clusters-api-openapi.yml
  format: yaml
  label: Conduktor Clusters API
  slug: conduktor-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conduktor/openapi/conduktor-clusters-api-openapi.yml
- filename: conduktor-groups-api-openapi.yml
  format: yaml
  label: Conduktor Groups API
  slug: conduktor-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conduktor/openapi/conduktor-groups-api-openapi.yml
- filename: conduktor-interceptors-api-openapi.yml
  format: yaml
  label: Conduktor Interceptors API
  slug: conduktor-interceptors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conduktor/openapi/conduktor-interceptors-api-openapi.yml
- filename: conduktor-self-service-api-openapi.yml
  format: yaml
  label: Conduktor Self-Service API
  slug: conduktor-self-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conduktor/openapi/conduktor-self-service-api-openapi.yml
- filename: conduktor-users-api-openapi.yml
  format: yaml
  label: Conduktor Users API
  slug: conduktor-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conduktor/openapi/conduktor-users-api-openapi.yml
- filename: conduktor-virtual-clusters-api-openapi.yml
  format: yaml
  label: Conduktor Virtual Clusters API
  slug: conduktor-virtual-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conduktor/openapi/conduktor-virtual-clusters-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: conduktor.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  1 04:00:31 2027 GMT
  host: www.conduktor.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 09:23:53 2027 GMT
  host: docs.conduktor.io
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
name: Conduktor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Conduktor, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Conduktor
provider_slug: conduktor
slug: conduktor-domain-security
source_filename: conduktor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.conduktor.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 04:00:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.conduktor.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 09:23:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: conduktor.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/conduktor/security/conduktor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache Kafka
- Streaming
- Data Governance
- Kafka Management
- Gateways
---
