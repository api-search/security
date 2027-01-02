---
api_specs:
- filename: projectnoosphere-org-annotations-api-openapi.yml
  format: yaml
  label: Project Noosphere Annotations API
  slug: projectnoosphere-org-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectnoosphere-org/openapi/projectnoosphere-org-annotations-api-openapi.yml
- filename: projectnoosphere-org-contributors-api-openapi.yml
  format: yaml
  label: Project Noosphere Contributors API
  slug: projectnoosphere-org-contributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectnoosphere-org/openapi/projectnoosphere-org-contributors-api-openapi.yml
- filename: projectnoosphere-org-moderation-api-openapi.yml
  format: yaml
  label: Project Noosphere Moderation API
  slug: projectnoosphere-org-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectnoosphere-org/openapi/projectnoosphere-org-moderation-api-openapi.yml
- filename: projectnoosphere-org-records-api-openapi.yml
  format: yaml
  label: Project Noosphere Records API
  slug: projectnoosphere-org-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectnoosphere-org/openapi/projectnoosphere-org-records-api-openapi.yml
- filename: projectnoosphere-org-revisions-api-openapi.yml
  format: yaml
  label: Project Noosphere Revisions API
  slug: projectnoosphere-org-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectnoosphere-org/openapi/projectnoosphere-org-revisions-api-openapi.yml
- filename: projectnoosphere-org-search-api-openapi.yml
  format: yaml
  label: Project Noosphere Search API
  slug: projectnoosphere-org-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectnoosphere-org/openapi/projectnoosphere-org-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild ";"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@projectnoosphere.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: projectnoosphere.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 23:01:30 2027 GMT
  host: projectnoosphere.org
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
name: Project Noosphere Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Project Noosphere, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Project Noosphere
provider_slug: projectnoosphere-org
slug: projectnoosphere-org-domain-security
source_filename: projectnoosphere-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: projectnoosphere.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:01:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: projectnoosphere.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \";\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@projectnoosphere.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/projectnoosphere-org/security/projectnoosphere-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Shared Memory
- Knowledge Base
---
