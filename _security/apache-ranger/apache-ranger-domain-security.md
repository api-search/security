---
api_specs:
- filename: apache-ranger-audit-api-openapi.yml
  format: yaml
  label: Apache Ranger Audit API
  slug: apache-ranger-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ranger/openapi/apache-ranger-audit-api-openapi.yml
- filename: apache-ranger-groups-api-openapi.yml
  format: yaml
  label: Apache Ranger Groups API
  slug: apache-ranger-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ranger/openapi/apache-ranger-groups-api-openapi.yml
- filename: apache-ranger-policies-api-openapi.yml
  format: yaml
  label: Apache Ranger Policies API
  slug: apache-ranger-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ranger/openapi/apache-ranger-policies-api-openapi.yml
- filename: apache-ranger-services-api-openapi.yml
  format: yaml
  label: Apache Ranger Services API
  slug: apache-ranger-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ranger/openapi/apache-ranger-services-api-openapi.yml
- filename: apache-ranger-users-api-openapi.yml
  format: yaml
  label: Apache Ranger Users API
  slug: apache-ranger-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-ranger/openapi/apache-ranger-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apache.org
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 10 19:48:00 2027 GMT
  host: apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: ranger.apache.org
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
name: Apache Ranger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache Ranger, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache Ranger
provider_slug: apache-ranger
slug: apache-ranger-domain-security
source_filename: apache-ranger-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 19:48:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ranger.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-ranger/security/apache-ranger-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Access Control
- Authorization
- Hadoop
- Policy Management
- Security
- Apache
- Open Source
---
