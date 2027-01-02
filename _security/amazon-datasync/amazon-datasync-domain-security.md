---
api_specs:
- filename: amazon-datasync-amazon-datasync-rest-api-api-openapi.yml
  format: yaml
  label: Amazon DataSync Amazon DataSync REST API
  slug: amazon-datasync-amazon-datasync-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-amazon-datasync-rest-api-api-openapi.yml
- filename: amazon-datasync-agent-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Agent API
  slug: amazon-datasync-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-agent-api-openapi.yml
- filename: amazon-datasync-location-azure-blob-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Azure Blob API
  slug: amazon-datasync-location-azure-blob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-azure-blob-api-openapi.yml
- filename: amazon-datasync-location-ef-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Ef API
  slug: amazon-datasync-location-ef-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-ef-api-openapi.yml
- filename: amazon-datasync-location-fsx-lustre-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Fsx Lustre API
  slug: amazon-datasync-location-fsx-lustre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-fsx-lustre-api-openapi.yml
- filename: amazon-datasync-location-fsx-ontap-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Fsx Ontap API
  slug: amazon-datasync-location-fsx-ontap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-fsx-ontap-api-openapi.yml
- filename: amazon-datasync-location-fsx-open-zf-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Fsx Open Zf API
  slug: amazon-datasync-location-fsx-open-zf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-fsx-open-zf-api-openapi.yml
- filename: amazon-datasync-location-fsx-window-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Fsx Window API
  slug: amazon-datasync-location-fsx-window-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-fsx-window-api-openapi.yml
- filename: amazon-datasync-location-hdf-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Hdf API
  slug: amazon-datasync-location-hdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-hdf-api-openapi.yml
- filename: amazon-datasync-location-nf-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Nf API
  slug: amazon-datasync-location-nf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-nf-api-openapi.yml
- filename: amazon-datasync-location-object-storage-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Object Storage API
  slug: amazon-datasync-location-object-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-object-storage-api-openapi.yml
- filename: amazon-datasync-location-smb-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Smb API
  slug: amazon-datasync-location-smb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-smb-api-openapi.yml
- filename: amazon-datasync-operations-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Operations API
  slug: amazon-datasync-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-operations-api-openapi.yml
- filename: amazon-datasync-task-execution-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Task Execution API
  slug: amazon-datasync-task-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-task-execution-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: datasync.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon DataSync Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon DataSync, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon DataSync
provider_slug: amazon-datasync
slug: amazon-datasync-domain-security
source_filename: amazon-datasync-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: datasync.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-datasync/security/amazon-datasync-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Data Transfer
- Migration
- Storage
- Automation
- Hybrid Cloud
---
