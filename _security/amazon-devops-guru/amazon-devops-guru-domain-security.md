---
api_specs:
- filename: amazon-devops-guru-accounts-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Accounts API
  slug: amazon-devops-guru-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-accounts-api-openapi.yml
- filename: amazon-devops-guru-anomalies-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Anomalies API
  slug: amazon-devops-guru-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-anomalies-api-openapi.yml
- filename: amazon-devops-guru-channels-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Channels API
  slug: amazon-devops-guru-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-channels-api-openapi.yml
- filename: amazon-devops-guru-cost-estimation-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Cost Estimation API
  slug: amazon-devops-guru-cost-estimation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-cost-estimation-api-openapi.yml
- filename: amazon-devops-guru-event-sources-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Event Sources API
  slug: amazon-devops-guru-event-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-event-sources-api-openapi.yml
- filename: amazon-devops-guru-events-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Events API
  slug: amazon-devops-guru-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-events-api-openapi.yml
- filename: amazon-devops-guru-feedback-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Feedback API
  slug: amazon-devops-guru-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-feedback-api-openapi.yml
- filename: amazon-devops-guru-insights-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Insights API
  slug: amazon-devops-guru-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-insights-api-openapi.yml
- filename: amazon-devops-guru-list-log-anomalies-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru List Log Anomalies API
  slug: amazon-devops-guru-list-log-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-list-log-anomalies-api-openapi.yml
- filename: amazon-devops-guru-organization-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Organization API
  slug: amazon-devops-guru-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-organization-api-openapi.yml
- filename: amazon-devops-guru-recommendations-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Recommendations API
  slug: amazon-devops-guru-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-recommendations-api-openapi.yml
- filename: amazon-devops-guru-resource-collections-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Resource Collections API
  slug: amazon-devops-guru-resource-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-resource-collections-api-openapi.yml
- filename: amazon-devops-guru-service-integrations-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Service Integrations API
  slug: amazon-devops-guru-service-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-service-integrations-api-openapi.yml
- filename: amazon-devops-guru-monitored-resources-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Monitored Resources API
  slug: amazon-devops-guru-monitored-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-monitored-resources-api-openapi.yml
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
- host: devops-guru.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon DevOps Guru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon DevOps Guru, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon DevOps Guru
provider_slug: amazon-devops-guru
slug: amazon-devops-guru-domain-security
source_filename: amazon-devops-guru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: devops-guru.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-devops-guru/security/amazon-devops-guru-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Anomaly Detection
- Amazon Web Services
- DevOps
- Machine Learning
- Operational Intelligence
---
