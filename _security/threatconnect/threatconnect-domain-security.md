---
api_specs:
- filename: threatconnect-apps-api-openapi.yml
  format: yaml
  label: ThreatConnect Apps API
  slug: threatconnect-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-apps-api-openapi.yml
- filename: threatconnect-batch-api-openapi.yml
  format: yaml
  label: ThreatConnect Batch API
  slug: threatconnect-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-batch-api-openapi.yml
- filename: threatconnect-cases-api-openapi.yml
  format: yaml
  label: ThreatConnect Cases API
  slug: threatconnect-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-cases-api-openapi.yml
- filename: threatconnect-custommetrics-api-openapi.yml
  format: yaml
  label: ThreatConnect Custommetrics API
  slug: threatconnect-custommetrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-custommetrics-api-openapi.yml
- filename: threatconnect-groups-api-openapi.yml
  format: yaml
  label: ThreatConnect Groups API
  slug: threatconnect-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-groups-api-openapi.yml
- filename: threatconnect-indicators-api-openapi.yml
  format: yaml
  label: ThreatConnect Indicators API
  slug: threatconnect-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-indicators-api-openapi.yml
- filename: threatconnect-notes-api-openapi.yml
  format: yaml
  label: ThreatConnect Notes API
  slug: threatconnect-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-notes-api-openapi.yml
- filename: threatconnect-notifications-api-openapi.yml
  format: yaml
  label: ThreatConnect Notifications API
  slug: threatconnect-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-notifications-api-openapi.yml
- filename: threatconnect-services-api-openapi.yml
  format: yaml
  label: ThreatConnect Services API
  slug: threatconnect-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-services-api-openapi.yml
- filename: threatconnect-tasks-api-openapi.yml
  format: yaml
  label: ThreatConnect Tasks API
  slug: threatconnect-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-tasks-api-openapi.yml
- filename: threatconnect-tc-taxii-api-openapi.yml
  format: yaml
  label: ThreatConnect Tc Taxii API
  slug: threatconnect-tc-taxii-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-tc-taxii-api-openapi.yml
- filename: threatconnect-threatconnect-api-api-openapi.yml
  format: yaml
  label: ThreatConnect ThreatConnect API
  slug: threatconnect-threatconnect-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-threatconnect-api-api-openapi.yml
- filename: threatconnect-token-api-openapi.yml
  format: yaml
  label: ThreatConnect Token API
  slug: threatconnect-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-token-api-openapi.yml
- filename: threatconnect-types-api-openapi.yml
  format: yaml
  label: ThreatConnect Types API
  slug: threatconnect-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-types-api-openapi.yml
- filename: threatconnect-victims-api-openapi.yml
  format: yaml
  label: ThreatConnect Victims API
  slug: threatconnect-victims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatconnect/openapi/threatconnect-victims-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: threatconnect.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - dropbox
  - google
  - miro
  - slack
hosts:
- cert_expires: Feb 14 09:38:04 2027 GMT
  host: docs.threatconnect.com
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
- host: companyabc.threatconnect.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ThreatConnect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ThreatConnect, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ThreatConnect
provider_slug: threatconnect
slug: threatconnect-domain-security
source_filename: threatconnect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.threatconnect.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:38:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: companyabc.threatconnect.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: threatconnect.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - dropbox\n  - google\n  - miro\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/threatconnect/security/threatconnect-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cybersecurity
- Threat Intelligence
- Security Operations
- Platform
---
