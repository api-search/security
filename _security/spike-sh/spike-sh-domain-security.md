---
api_specs:
- filename: spike-sh-alert-rules-api-openapi.yml
  format: yaml
  label: Spike.sh Alert Rules API
  slug: spike-sh-alert-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-alert-rules-api-openapi.yml
- filename: spike-sh-components-api-openapi.yml
  format: yaml
  label: Spike.sh Components API
  slug: spike-sh-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-components-api-openapi.yml
- filename: spike-sh-escalations-api-openapi.yml
  format: yaml
  label: Spike.sh Escalations API
  slug: spike-sh-escalations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-escalations-api-openapi.yml
- filename: spike-sh-incident-actions-api-openapi.yml
  format: yaml
  label: Spike.sh Incident Actions API
  slug: spike-sh-incident-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-incident-actions-api-openapi.yml
- filename: spike-sh-incidents-api-openapi.yml
  format: yaml
  label: Spike.sh Incidents API
  slug: spike-sh-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-incidents-api-openapi.yml
- filename: spike-sh-integrations-api-openapi.yml
  format: yaml
  label: Spike.sh Integrations API
  slug: spike-sh-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-integrations-api-openapi.yml
- filename: spike-sh-on-call-overrides-api-openapi.yml
  format: yaml
  label: Spike.sh On-Call Overrides API
  slug: spike-sh-on-call-overrides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-on-call-overrides-api-openapi.yml
- filename: spike-sh-on-call-schedules-api-openapi.yml
  format: yaml
  label: Spike.sh On-Call Schedules API
  slug: spike-sh-on-call-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-on-call-schedules-api-openapi.yml
- filename: spike-sh-orgs-api-openapi.yml
  format: yaml
  label: Spike.sh Orgs API
  slug: spike-sh-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-orgs-api-openapi.yml
- filename: spike-sh-planned-maintenances-api-openapi.yml
  format: yaml
  label: Spike.sh Planned Maintenances API
  slug: spike-sh-planned-maintenances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-planned-maintenances-api-openapi.yml
- filename: spike-sh-services-api-openapi.yml
  format: yaml
  label: Spike.sh Services API
  slug: spike-sh-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-services-api-openapi.yml
- filename: spike-sh-status-page-incidents-api-openapi.yml
  format: yaml
  label: Spike.sh Status Page Incidents API
  slug: spike-sh-status-page-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-status-page-incidents-api-openapi.yml
- filename: spike-sh-status-pages-api-openapi.yml
  format: yaml
  label: Spike.sh Status Pages API
  slug: spike-sh-status-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-status-pages-api-openapi.yml
- filename: spike-sh-subscribers-api-openapi.yml
  format: yaml
  label: Spike.sh Subscribers API
  slug: spike-sh-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-subscribers-api-openapi.yml
- filename: spike-sh-suppressed-incidents-api-openapi.yml
  format: yaml
  label: Spike.sh Suppressed Incidents API
  slug: spike-sh-suppressed-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-suppressed-incidents-api-openapi.yml
- filename: spike-sh-teams-api-openapi.yml
  format: yaml
  label: Spike.sh Teams API
  slug: spike-sh-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-teams-api-openapi.yml
- filename: spike-sh-users-api-openapi.yml
  format: yaml
  label: Spike.sh Users API
  slug: spike-sh-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spike-sh/openapi/spike-sh-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: spike.sh
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Jan 31 16:29:11 2027 GMT
  host: spike.sh
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 25 13:24:19 2027 GMT
  host: docs.spike.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: api.spike.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spike.sh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spike.sh, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Spike.sh
provider_slug: spike-sh
slug: spike-sh-domain-security
source_filename: spike-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spike.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 16:29:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.spike.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 13:24:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.spike.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: spike.sh\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spike-sh/security/spike-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Incident Management
- On-Call
- Alerting
- Escalation Policies
- Status Pages
- Monitoring
- DevOps
- SRE
---
