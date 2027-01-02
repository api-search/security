---
api_specs:
- filename: amazon-managed-grafana-tags-api-openapi.yml
  format: yaml
  label: Amazon Managed Grafana Tags API
  slug: amazon-managed-grafana-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-grafana/openapi/amazon-managed-grafana-tags-api-openapi.yml
- filename: amazon-managed-grafana-versions-api-openapi.yml
  format: yaml
  label: Amazon Managed Grafana Versions API
  slug: amazon-managed-grafana-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-grafana/openapi/amazon-managed-grafana-versions-api-openapi.yml
- filename: amazon-managed-grafana-workspaces-api-openapi.yml
  format: yaml
  label: Amazon Managed Grafana Workspaces API
  slug: amazon-managed-grafana-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-grafana/openapi/amazon-managed-grafana-workspaces-api-openapi.yml
- filename: amazon-managed-grafana-serviceaccounts-api-openapi.yml
  format: yaml
  label: Amazon Managed Grafana Managed Grafana Serviceaccounts API
  slug: amazon-managed-grafana-serviceaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-grafana/openapi/amazon-managed-grafana-serviceaccounts-api-openapi.yml
- filename: amazon-managed-grafana-tokens-api-openapi.yml
  format: yaml
  label: Amazon Managed Grafana Managed Grafana Tokens API
  slug: amazon-managed-grafana-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-managed-grafana/openapi/amazon-managed-grafana-tokens-api-openapi.yml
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
- host: grafana.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon Managed Grafana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Managed Grafana, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Managed Grafana
provider_slug: amazon-managed-grafana
slug: amazon-managed-grafana-domain-security
source_filename: amazon-managed-grafana-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: grafana.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-managed-grafana/security/amazon-managed-grafana-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Dashboards
- Monitoring
- Observability
- Visualization
- Data Visualization
---
