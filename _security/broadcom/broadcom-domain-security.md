---
api_specs:
- filename: broadcom-alerts-api-openapi.yml
  format: yaml
  label: Broadcom Alerts API
  slug: broadcom-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-alerts-api-openapi.yml
- filename: broadcom-api-tokens-api-openapi.yml
  format: yaml
  label: Broadcom API Tokens API
  slug: broadcom-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-api-tokens-api-openapi.yml
- filename: broadcom-authentication-api-openapi.yml
  format: yaml
  label: Broadcom Authentication API
  slug: broadcom-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-authentication-api-openapi.yml
- filename: broadcom-content-library-api-openapi.yml
  format: yaml
  label: Broadcom Content Library API
  slug: broadcom-content-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-content-library-api-openapi.yml
- filename: broadcom-dashboards-api-openapi.yml
  format: yaml
  label: Broadcom Dashboards API
  slug: broadcom-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-dashboards-api-openapi.yml
- filename: broadcom-datastores-api-openapi.yml
  format: yaml
  label: Broadcom Datastores API
  slug: broadcom-datastores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-datastores-api-openapi.yml
- filename: broadcom-events-api-openapi.yml
  format: yaml
  label: Broadcom Events API
  slug: broadcom-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-events-api-openapi.yml
- filename: broadcom-network-pools-api-openapi.yml
  format: yaml
  label: Broadcom Network Pools API
  slug: broadcom-network-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-network-pools-api-openapi.yml
- filename: broadcom-networks-api-openapi.yml
  format: yaml
  label: Broadcom Networks API
  slug: broadcom-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-networks-api-openapi.yml
- filename: broadcom-proxies-api-openapi.yml
  format: yaml
  label: Broadcom Proxies API
  slug: broadcom-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-proxies-api-openapi.yml
- filename: broadcom-query-api-openapi.yml
  format: yaml
  label: Broadcom Query API
  slug: broadcom-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-query-api-openapi.yml
- filename: broadcom-session-api-openapi.yml
  format: yaml
  label: Broadcom Session API
  slug: broadcom-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-session-api-openapi.yml
- filename: broadcom-sources-api-openapi.yml
  format: yaml
  label: Broadcom Sources API
  slug: broadcom-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-sources-api-openapi.yml
- filename: broadcom-tagging-api-openapi.yml
  format: yaml
  label: Broadcom Tagging API
  slug: broadcom-tagging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-tagging-api-openapi.yml
- filename: broadcom-tasks-api-openapi.yml
  format: yaml
  label: Broadcom Tasks API
  slug: broadcom-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-tasks-api-openapi.yml
- filename: broadcom-upgrades-api-openapi.yml
  format: yaml
  label: Broadcom Upgrades API
  slug: broadcom-upgrades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-upgrades-api-openapi.yml
- filename: broadcom-virtual-machines-api-openapi.yml
  format: yaml
  label: Broadcom Virtual Machines API
  slug: broadcom-virtual-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-virtual-machines-api-openapi.yml
- filename: broadcom-workload-domains-api-openapi.yml
  format: yaml
  label: Broadcom Workload Domains API
  slug: broadcom-workload-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-workload-domains-api-openapi.yml
- filename: broadcom-clusters-api-openapi.yml
  format: yaml
  label: Broadcom Clusters API
  slug: broadcom-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-clusters-api-openapi.yml
- filename: broadcom-hosts-api-openapi.yml
  format: yaml
  label: Broadcom Hosts API
  slug: broadcom-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/broadcom/openapi/broadcom-hosts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: broadcom.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: broadcom.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: developer.broadcom.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Broadcom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Broadcom, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Broadcom
provider_slug: broadcom
slug: broadcom-domain-security
source_filename: broadcom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: broadcom.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.broadcom.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: broadcom.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/broadcom/security/broadcom-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Cloud Infrastructure
- Gateways
- Management
- Networks
- Observability
- Virtualization
- Fortune 500
- Broadcom
---
