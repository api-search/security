---
api_specs:
- filename: tufin-compliance-api-openapi.yml
  format: yaml
  label: Tufin Compliance API
  slug: tufin-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tufin/openapi/tufin-compliance-api-openapi.yml
- filename: tufin-devices-api-openapi.yml
  format: yaml
  label: Tufin Devices API
  slug: tufin-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tufin/openapi/tufin-devices-api-openapi.yml
- filename: tufin-objects-api-openapi.yml
  format: yaml
  label: Tufin Objects API
  slug: tufin-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tufin/openapi/tufin-objects-api-openapi.yml
- filename: tufin-revisions-api-openapi.yml
  format: yaml
  label: Tufin Revisions API
  slug: tufin-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tufin/openapi/tufin-revisions-api-openapi.yml
- filename: tufin-rules-api-openapi.yml
  format: yaml
  label: Tufin Rules API
  slug: tufin-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tufin/openapi/tufin-rules-api-openapi.yml
- filename: tufin-tasks-api-openapi.yml
  format: yaml
  label: Tufin Tasks API
  slug: tufin-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tufin/openapi/tufin-tasks-api-openapi.yml
- filename: tufin-tickets-api-openapi.yml
  format: yaml
  label: Tufin Tickets API
  slug: tufin-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tufin/openapi/tufin-tickets-api-openapi.yml
- filename: tufin-topology-api-openapi.yml
  format: yaml
  label: Tufin Topology API
  slug: tufin-topology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tufin/openapi/tufin-topology-api-openapi.yml
- filename: tufin-users-api-openapi.yml
  format: yaml
  label: Tufin Users API
  slug: tufin-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tufin/openapi/tufin-users-api-openapi.yml
- filename: tufin-workflow-definitions-api-openapi.yml
  format: yaml
  label: Tufin Workflow Definitions API
  slug: tufin-workflow-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tufin/openapi/tufin-workflow-definitions-api-openapi.yml
- filename: tufin-zones-api-openapi.yml
  format: yaml
  label: Tufin Zones API
  slug: tufin-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tufin/openapi/tufin-zones-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tufin.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - openai
  - slack
hosts:
- cert_expires: Jan 26 23:59:59 2027 GMT
  host: forum.tufin.com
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
- cert_expires: Mar 17 07:04:54 2027 GMT
  host: www.tufin.com
  hsts: false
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
name: Tufin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tufin, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tufin
provider_slug: tufin
slug: tufin-domain-security
source_filename: tufin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forum.tufin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.tufin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 07:04:54 2027 GMT\n  hsts: false\ndomains:\n- domain: tufin.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n\
  \  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tufin/security/tufin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Security
- Compliance
- Firewall Management
- Network Security
- Network Topology
- Policy Orchestration
- Risk Management
- Security Policy Management
- Zero Trust
---
