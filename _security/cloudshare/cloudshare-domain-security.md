---
api_specs:
- filename: cloudshare-class-api-openapi.yml
  format: yaml
  label: Cloudshare Class API
  slug: cloudshare-class-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-class-api-openapi.yml
- filename: cloudshare-classanalytics-api-openapi.yml
  format: yaml
  label: Cloudshare Class Analytics API
  slug: cloudshare-classanalytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-classanalytics-api-openapi.yml
- filename: cloudshare-cloudfolders-api-openapi.yml
  format: yaml
  label: Cloudshare Cloudfolders API
  slug: cloudshare-cloudfolders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-cloudfolders-api-openapi.yml
- filename: cloudshare-cloudshare-api-api-openapi.yml
  format: yaml
  label: Cloudshare Cloudshare API
  slug: cloudshare-cloudshare-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-cloudshare-api-api-openapi.yml
- filename: cloudshare-default-api-openapi.yml
  format: yaml
  label: Cloudshare .. API
  slug: cloudshare-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-default-api-openapi.yml
- filename: cloudshare-envs-api-openapi.yml
  format: yaml
  label: Cloudshare Envs API
  slug: cloudshare-envs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-envs-api-openapi.yml
- filename: cloudshare-externalclouds-api-openapi.yml
  format: yaml
  label: Cloudshare Externalclouds API
  slug: cloudshare-externalclouds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-externalclouds-api-openapi.yml
- filename: cloudshare-id-api-openapi.yml
  format: yaml
  label: Cloudshare ID API
  slug: cloudshare-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-id-api-openapi.yml
- filename: cloudshare-instructors-api-openapi.yml
  format: yaml
  label: Cloudshare Instructors API
  slug: cloudshare-instructors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-instructors-api-openapi.yml
- filename: cloudshare-invitations-api-openapi.yml
  format: yaml
  label: Cloudshare Invitations API
  slug: cloudshare-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-invitations-api-openapi.yml
- filename: cloudshare-projects-api-openapi.yml
  format: yaml
  label: Cloudshare Projects API
  slug: cloudshare-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-projects-api-openapi.yml
- filename: cloudshare-snapshots-api-openapi.yml
  format: yaml
  label: Cloudshare Snapshots API
  slug: cloudshare-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-snapshots-api-openapi.yml
- filename: cloudshare-users-api-openapi.yml
  format: yaml
  label: Cloudshare Users API
  slug: cloudshare-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-users-api-openapi.yml
- filename: cloudshare-vms-api-openapi.yml
  format: yaml
  label: Cloudshare Vms API
  slug: cloudshare-vms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-vms-api-openapi.yml
- filename: cloudshare-webhooks-api-openapi.yml
  format: yaml
  label: Cloudshare Webhooks API
  slug: cloudshare-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudshare/openapi/cloudshare-webhooks-api-openapi.yml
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
  domain: cloudshare.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - google
  - hubspot
  - postman
  - slack
hosts:
- cert_expires: Feb 18 20:17:47 2027 GMT
  host: www.cloudshare.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 07:29:43 2027 GMT
  host: docs.cloudshare.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cloudshare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloudshare, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cloudshare
provider_slug: cloudshare
slug: cloudshare-domain-security
source_filename: cloudshare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloudshare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 20:17:47 2027 GMT\n  hsts: false\n- host: docs.cloudshare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:29:43 2027 GMT\n  hsts: false\ndomains:\n- domain: cloudshare.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - google\n  - hubspot\n  - postman\n  - slack\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudshare/security/cloudshare-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cloud
- Virtual Labs
- Training
- Sandbox
- Enterprise
---
