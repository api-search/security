---
api_specs:
- filename: oracle-enterprise-manager-blackouts-api-openapi.yml
  format: yaml
  label: Oracle Enterprise Manager Blackouts API
  slug: oracle-enterprise-manager-blackouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-enterprise-manager/openapi/oracle-enterprise-manager-blackouts-api-openapi.yml
- filename: oracle-enterprise-manager-events-api-openapi.yml
  format: yaml
  label: Oracle Enterprise Manager Events API
  slug: oracle-enterprise-manager-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-enterprise-manager/openapi/oracle-enterprise-manager-events-api-openapi.yml
- filename: oracle-enterprise-manager-global-target-properties-api-openapi.yml
  format: yaml
  label: Oracle Enterprise Manager Global Target Properties API
  slug: oracle-enterprise-manager-global-target-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-enterprise-manager/openapi/oracle-enterprise-manager-global-target-properties-api-openapi.yml
- filename: oracle-enterprise-manager-incidents-api-openapi.yml
  format: yaml
  label: Oracle Enterprise Manager Incidents API
  slug: oracle-enterprise-manager-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-enterprise-manager/openapi/oracle-enterprise-manager-incidents-api-openapi.yml
- filename: oracle-enterprise-manager-metrics-api-openapi.yml
  format: yaml
  label: Oracle Enterprise Manager Metrics API
  slug: oracle-enterprise-manager-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-enterprise-manager/openapi/oracle-enterprise-manager-metrics-api-openapi.yml
- filename: oracle-enterprise-manager-targets-api-openapi.yml
  format: yaml
  label: Oracle Enterprise Manager Targets API
  slug: oracle-enterprise-manager-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-enterprise-manager/openapi/oracle-enterprise-manager-targets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oracle.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - webex
  - zoom
hosts:
- cert_expires: Jun  6 23:59:59 2027 GMT
  host: oracle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: www.oracle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: docs.oracle.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Oracle Enterprise Manager Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oracle Enterprise Manager, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Oracle Enterprise Manager
provider_slug: oracle-enterprise-manager
slug: oracle-enterprise-manager-domain-security
source_filename: oracle-enterprise-manager-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oracle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.oracle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.oracle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: oracle.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - webex\n  - zoom\n  mx: 2\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oracle-enterprise-manager/security/oracle-enterprise-manager-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Management
- Database Management
- Enterprise Management
- Infrastructure Management
- Monitoring
- Oracle
---
