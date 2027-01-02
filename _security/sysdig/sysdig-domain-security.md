---
api_specs:
- filename: sysdig-activity-audit-api-openapi.yml
  format: yaml
  label: Sysdig Activity Audit API
  slug: sysdig-activity-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysdig/openapi/sysdig-activity-audit-api-openapi.yml
- filename: sysdig-alerts-api-openapi.yml
  format: yaml
  label: Sysdig Alerts API
  slug: sysdig-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysdig/openapi/sysdig-alerts-api-openapi.yml
- filename: sysdig-compliance-api-openapi.yml
  format: yaml
  label: Sysdig Compliance API
  slug: sysdig-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysdig/openapi/sysdig-compliance-api-openapi.yml
- filename: sysdig-dashboards-api-openapi.yml
  format: yaml
  label: Sysdig Dashboards API
  slug: sysdig-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysdig/openapi/sysdig-dashboards-api-openapi.yml
- filename: sysdig-events-api-openapi.yml
  format: yaml
  label: Sysdig Events API
  slug: sysdig-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysdig/openapi/sysdig-events-api-openapi.yml
- filename: sysdig-image-scanning-api-openapi.yml
  format: yaml
  label: Sysdig Image Scanning API
  slug: sysdig-image-scanning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysdig/openapi/sysdig-image-scanning-api-openapi.yml
- filename: sysdig-metrics-api-openapi.yml
  format: yaml
  label: Sysdig Metrics API
  slug: sysdig-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysdig/openapi/sysdig-metrics-api-openapi.yml
- filename: sysdig-notification-channels-api-openapi.yml
  format: yaml
  label: Sysdig Notification Channels API
  slug: sysdig-notification-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysdig/openapi/sysdig-notification-channels-api-openapi.yml
- filename: sysdig-policies-api-openapi.yml
  format: yaml
  label: Sysdig Policies API
  slug: sysdig-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysdig/openapi/sysdig-policies-api-openapi.yml
- filename: sysdig-rules-api-openapi.yml
  format: yaml
  label: Sysdig Rules API
  slug: sysdig-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysdig/openapi/sysdig-rules-api-openapi.yml
- filename: sysdig-sbom-api-openapi.yml
  format: yaml
  label: Sysdig SBOM API
  slug: sysdig-sbom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysdig/openapi/sysdig-sbom-api-openapi.yml
- filename: sysdig-teams-api-openapi.yml
  format: yaml
  label: Sysdig Teams API
  slug: sysdig-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysdig/openapi/sysdig-teams-api-openapi.yml
- filename: sysdig-vulnerabilities-api-openapi.yml
  format: yaml
  label: Sysdig Vulnerabilities API
  slug: sysdig-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sysdig/openapi/sysdig-vulnerabilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sysdig.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: sysdig.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 07:20:56 2027 GMT
  host: docs.sysdig.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 21:35:29 2027 GMT
  host: api.us1.sysdig.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sysdig Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sysdig, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sysdig
provider_slug: sysdig
slug: sysdig-domain-security
source_filename: sysdig-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sysdig.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sysdig.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 07:20:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.us1.sysdig.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 21:35:29 2027 GMT\n  hsts: null\ndomains:\n- domain: sysdig.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n\
  \  - cisco\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sysdig/security/sysdig-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Security
- Containers
- Kubernetes
- Runtime Security
- Security
- Vulnerability Management
- Monitoring
- Observability
- CSPM
- Compliance
---
