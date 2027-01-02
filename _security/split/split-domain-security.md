---
api_specs:
- filename: split-admin-api-openapi.yml
  format: yaml
  label: Split Admin API
  slug: split-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/split/openapi/split-admin-api-openapi.yml
- filename: split-evaluation-api-openapi.yml
  format: yaml
  label: Split Evaluation API
  slug: split-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/split/openapi/split-evaluation-api-openapi.yml
- filename: split-events-api-openapi.yml
  format: yaml
  label: Split Events API
  slug: split-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/split/openapi/split-events-api-openapi.yml
- filename: split-feature-flag-definitions-api-openapi.yml
  format: yaml
  label: Split Feature Flag Definitions API
  slug: split-feature-flag-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/split/openapi/split-feature-flag-definitions-api-openapi.yml
- filename: split-feature-flags-api-openapi.yml
  format: yaml
  label: Split Feature Flags API
  slug: split-feature-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/split/openapi/split-feature-flags-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "aws.amazon.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:infra@split.io"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: true
  domain: split.io
  spf: true
hosts:
- cert_expires: Mar  3 22:56:01 2027 GMT
  host: docs.split.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 17 11:02:54 2027 GMT
  host: www.split.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  9 13:27:16 2027 GMT
  host: help.split.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Split Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Split, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Split
provider_slug: split
slug: split-domain-security
source_filename: split-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.split.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 22:56:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.split.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 11:02:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.split.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 13:27:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: split.io\n  dnssec: true\n  caa:\n  - 0 issue \"aws.amazon.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:infra@split.io\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/split/security/split-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Experimentation
- Feature Flags
- Feature Management
- Rollouts
- SDK
---
