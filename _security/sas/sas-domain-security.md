---
api_specs:
- filename: sas-cas-api-openapi.yml
  format: yaml
  label: SAS Institute CAS API
  slug: sas-cas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sas/openapi/sas-cas-api-openapi.yml
- filename: sas-decisions-api-openapi.yml
  format: yaml
  label: SAS Institute Decisions API
  slug: sas-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sas/openapi/sas-decisions-api-openapi.yml
- filename: sas-files-api-openapi.yml
  format: yaml
  label: SAS Institute Files API
  slug: sas-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sas/openapi/sas-files-api-openapi.yml
- filename: sas-folders-api-openapi.yml
  format: yaml
  label: SAS Institute Folders API
  slug: sas-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sas/openapi/sas-folders-api-openapi.yml
- filename: sas-identities-api-openapi.yml
  format: yaml
  label: SAS Institute Identities API
  slug: sas-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sas/openapi/sas-identities-api-openapi.yml
- filename: sas-jobs-api-openapi.yml
  format: yaml
  label: SAS Institute Jobs API
  slug: sas-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sas/openapi/sas-jobs-api-openapi.yml
- filename: sas-logon-api-openapi.yml
  format: yaml
  label: SAS Institute Logon API
  slug: sas-logon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sas/openapi/sas-logon-api-openapi.yml
- filename: sas-models-api-openapi.yml
  format: yaml
  label: SAS Institute Models API
  slug: sas-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sas/openapi/sas-models-api-openapi.yml
- filename: sas-reports-api-openapi.yml
  format: yaml
  label: SAS Institute Reports API
  slug: sas-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sas/openapi/sas-reports-api-openapi.yml
- filename: sas-business-rules-api-openapi.yml
  format: yaml
  label: SAS Institute Business Rules API
  slug: sas-business-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sas/openapi/sas-business-rules-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:abuse@sas.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sas.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - twilio
hosts:
- cert_expires: Feb  2 23:59:59 2027 GMT
  host: www.sas.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: developer.sas.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SAS Institute Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SAS Institute, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SAS Institute
provider_slug: sas
slug: sas-domain-security
source_filename: sas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.sas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sas.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:abuse@sas.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sas/security/sas-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Analytics
- Data Management
- Artificial Intelligence
- Machine Learning
- Software
---
