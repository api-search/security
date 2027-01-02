---
api_specs:
- filename: infinidat-components-api-openapi.yml
  format: yaml
  label: Infinidat Components API
  slug: infinidat-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinidat/openapi/infinidat-components-api-openapi.yml
- filename: infinidat-config-api-openapi.yml
  format: yaml
  label: Infinidat Config API
  slug: infinidat-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinidat/openapi/infinidat-config-api-openapi.yml
- filename: infinidat-filesystems-api-openapi.yml
  format: yaml
  label: Infinidat Filesystems API
  slug: infinidat-filesystems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinidat/openapi/infinidat-filesystems-api-openapi.yml
- filename: infinidat-hosts-api-openapi.yml
  format: yaml
  label: Infinidat Hosts API
  slug: infinidat-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinidat/openapi/infinidat-hosts-api-openapi.yml
- filename: infinidat-metadata-api-openapi.yml
  format: yaml
  label: Infinidat Metadata API
  slug: infinidat-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinidat/openapi/infinidat-metadata-api-openapi.yml
- filename: infinidat-pools-api-openapi.yml
  format: yaml
  label: Infinidat Pools API
  slug: infinidat-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinidat/openapi/infinidat-pools-api-openapi.yml
- filename: infinidat-system-api-openapi.yml
  format: yaml
  label: Infinidat System API
  slug: infinidat-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinidat/openapi/infinidat-system-api-openapi.yml
- filename: infinidat-users-api-openapi.yml
  format: yaml
  label: Infinidat Users API
  slug: infinidat-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinidat/openapi/infinidat-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: infinidat.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
hosts:
- cert_expires: Mar  4 11:24:21 2027 GMT
  host: www.infinidat.com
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
- cert_expires: Jan 28 23:45:02 2027 GMT
  host: support.infinidat.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Infinidat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infinidat, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Infinidat
provider_slug: infinidat
slug: infinidat-domain-security
source_filename: infinidat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.infinidat.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 11:24:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.infinidat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:45:02 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\ndomains:\n- domain: infinidat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infinidat/security/infinidat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Storage
- Enterprise Storage
- Data Infrastructure
- Data Protection
- Cyber Resilience
- Backup and Recovery
- Kubernetes
- Infrastructure
- On-Premises
---
