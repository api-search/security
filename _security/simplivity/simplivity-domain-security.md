---
api_specs:
- filename: simplivity-backups-api-openapi.yml
  format: yaml
  label: SimpliVity Backups API
  slug: simplivity-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplivity/openapi/simplivity-backups-api-openapi.yml
- filename: simplivity-cluster-groups-api-openapi.yml
  format: yaml
  label: SimpliVity Cluster Groups API
  slug: simplivity-cluster-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplivity/openapi/simplivity-cluster-groups-api-openapi.yml
- filename: simplivity-datastores-api-openapi.yml
  format: yaml
  label: SimpliVity Datastores API
  slug: simplivity-datastores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplivity/openapi/simplivity-datastores-api-openapi.yml
- filename: simplivity-external-stores-api-openapi.yml
  format: yaml
  label: SimpliVity External Stores API
  slug: simplivity-external-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplivity/openapi/simplivity-external-stores-api-openapi.yml
- filename: simplivity-hosts-api-openapi.yml
  format: yaml
  label: SimpliVity Hosts API
  slug: simplivity-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplivity/openapi/simplivity-hosts-api-openapi.yml
- filename: simplivity-omnistack-clusters-api-openapi.yml
  format: yaml
  label: SimpliVity Omnistack Clusters API
  slug: simplivity-omnistack-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplivity/openapi/simplivity-omnistack-clusters-api-openapi.yml
- filename: simplivity-policies-api-openapi.yml
  format: yaml
  label: SimpliVity Policies API
  slug: simplivity-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplivity/openapi/simplivity-policies-api-openapi.yml
- filename: simplivity-security-api-openapi.yml
  format: yaml
  label: SimpliVity Security API
  slug: simplivity-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplivity/openapi/simplivity-security-api-openapi.yml
- filename: simplivity-tasks-api-openapi.yml
  format: yaml
  label: SimpliVity Tasks API
  slug: simplivity-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplivity/openapi/simplivity-tasks-api-openapi.yml
- filename: simplivity-virtual-machines-api-openapi.yml
  format: yaml
  label: SimpliVity Virtual Machines API
  slug: simplivity-virtual-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplivity/openapi/simplivity-virtual-machines-api-openapi.yml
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
  domain: hpe.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb  4 23:59:59 2027 GMT
  host: www.hpe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SimpliVity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SimpliVity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SimpliVity
provider_slug: simplivity
slug: simplivity-domain-security
source_filename: simplivity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hpe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hpe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simplivity/security/simplivity-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Big Data
- Hyperconverged Infrastructure
- Virtualization
- Backup
- Disaster Recovery
- Data Center
- Storage
- Cloud Infrastructure
- HPE
---
