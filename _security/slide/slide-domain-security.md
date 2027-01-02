---
api_specs:
- filename: slide-accounts-api-openapi.yml
  format: yaml
  label: Slide Accounts API
  slug: slide-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-accounts-api-openapi.yml
- filename: slide-agents-api-openapi.yml
  format: yaml
  label: Slide Agents API
  slug: slide-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-agents-api-openapi.yml
- filename: slide-alerts-api-openapi.yml
  format: yaml
  label: Slide Alerts API
  slug: slide-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-alerts-api-openapi.yml
- filename: slide-audits-api-openapi.yml
  format: yaml
  label: Slide Audits API
  slug: slide-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-audits-api-openapi.yml
- filename: slide-backups-api-openapi.yml
  format: yaml
  label: Slide Backups API
  slug: slide-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-backups-api-openapi.yml
- filename: slide-clients-api-openapi.yml
  format: yaml
  label: Slide Clients API
  slug: slide-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-clients-api-openapi.yml
- filename: slide-devices-api-openapi.yml
  format: yaml
  label: Slide Devices API
  slug: slide-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-devices-api-openapi.yml
- filename: slide-networks-api-openapi.yml
  format: yaml
  label: Slide Networks API
  slug: slide-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-networks-api-openapi.yml
- filename: slide-restores-file-api-openapi.yml
  format: yaml
  label: Slide Restores (File) API
  slug: slide-restores-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-restores-file-api-openapi.yml
- filename: slide-restores-image-api-openapi.yml
  format: yaml
  label: Slide Restores (Image) API
  slug: slide-restores-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-restores-image-api-openapi.yml
- filename: slide-restores-push-api-openapi.yml
  format: yaml
  label: Slide Restores (Push) API
  slug: slide-restores-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-restores-push-api-openapi.yml
- filename: slide-restores-virtual-machine-api-openapi.yml
  format: yaml
  label: Slide Restores (Virtual Machine) API
  slug: slide-restores-virtual-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-restores-virtual-machine-api-openapi.yml
- filename: slide-snapshots-api-openapi.yml
  format: yaml
  label: Slide Snapshots API
  slug: slide-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-snapshots-api-openapi.yml
- filename: slide-users-api-openapi.yml
  format: yaml
  label: Slide Users API
  slug: slide-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slide/openapi/slide-users-api-openapi.yml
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
  domain: slide.tech
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  7 12:14:16 2027 GMT
  host: slide.tech
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 12:08:47 2027 GMT
  host: docs.slide.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 10:35:51 2027 GMT
  host: api.slide.tech
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Slide Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slide, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Slide
provider_slug: slide
slug: slide-domain-security
source_filename: slide-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slide.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 12:14:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.slide.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 12:08:47 2027 GMT\n  hsts: false\n- host: api.slide.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 10:35:51 2027 GMT\n  hsts: null\ndomains:\n- domain: slide.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slide/security/slide-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Backup
- Disaster Recovery
- Business Continuity
- BCDR
- Managed Service Providers
- MSP
- Data Protection
- Cloud Storage
- Virtualization
---
