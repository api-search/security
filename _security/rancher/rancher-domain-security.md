---
api_specs:
- filename: rancher-apps-api-openapi.yml
  format: yaml
  label: Rancher Apps API
  slug: rancher-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rancher/openapi/rancher-apps-api-openapi.yml
- filename: rancher-catalogs-api-openapi.yml
  format: yaml
  label: Rancher Catalogs API
  slug: rancher-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rancher/openapi/rancher-catalogs-api-openapi.yml
- filename: rancher-clusters-api-openapi.yml
  format: yaml
  label: Rancher Clusters API
  slug: rancher-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rancher/openapi/rancher-clusters-api-openapi.yml
- filename: rancher-nodes-api-openapi.yml
  format: yaml
  label: Rancher Nodes API
  slug: rancher-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rancher/openapi/rancher-nodes-api-openapi.yml
- filename: rancher-projects-api-openapi.yml
  format: yaml
  label: Rancher Projects API
  slug: rancher-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rancher/openapi/rancher-projects-api-openapi.yml
- filename: rancher-roles-api-openapi.yml
  format: yaml
  label: Rancher Roles API
  slug: rancher-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rancher/openapi/rancher-roles-api-openapi.yml
- filename: rancher-tokens-api-openapi.yml
  format: yaml
  label: Rancher Tokens API
  slug: rancher-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rancher/openapi/rancher-tokens-api-openapi.yml
- filename: rancher-users-api-openapi.yml
  format: yaml
  label: Rancher Users API
  slug: rancher-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rancher/openapi/rancher-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rancher.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: www.rancher.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 09:48:49 2027 GMT
  host: ranchermanager.docs.rancher.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rancher Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rancher, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rancher
provider_slug: rancher
slug: rancher-domain-security
source_filename: rancher-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rancher.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ranchermanager.docs.rancher.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 09:48:49 2027 GMT\n  hsts: false\ndomains:\n- domain: rancher.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/rancher/security/rancher-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cluster Management
- Containers
- Kubernetes
- Multi-Cluster
- Open Source
- SUSE
- Platform Engineering
---
