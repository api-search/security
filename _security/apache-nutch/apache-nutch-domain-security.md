---
api_specs:
- filename: apache-nutch-admin-api-openapi.yml
  format: yaml
  label: Apache Nutch Admin API
  slug: apache-nutch-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-nutch/openapi/apache-nutch-admin-api-openapi.yml
- filename: apache-nutch-configuration-api-openapi.yml
  format: yaml
  label: Apache Nutch Configuration API
  slug: apache-nutch-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-nutch/openapi/apache-nutch-configuration-api-openapi.yml
- filename: apache-nutch-database-api-openapi.yml
  format: yaml
  label: Apache Nutch Database API
  slug: apache-nutch-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-nutch/openapi/apache-nutch-database-api-openapi.yml
- filename: apache-nutch-job-api-openapi.yml
  format: yaml
  label: Apache Nutch Job API
  slug: apache-nutch-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-nutch/openapi/apache-nutch-job-api-openapi.yml
- filename: apache-nutch-reader-api-openapi.yml
  format: yaml
  label: Apache Nutch Reader API
  slug: apache-nutch-reader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-nutch/openapi/apache-nutch-reader-api-openapi.yml
- filename: apache-nutch-seed-api-openapi.yml
  format: yaml
  label: Apache Nutch Seed API
  slug: apache-nutch-seed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-nutch/openapi/apache-nutch-seed-api-openapi.yml
- filename: apache-nutch-services-api-openapi.yml
  format: yaml
  label: Apache Nutch Services API
  slug: apache-nutch-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-nutch/openapi/apache-nutch-services-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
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
- cert_expires: Mar  5 16:38:10 2027 GMT
  host: cwiki.apache.org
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
name: Apache Nutch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache Nutch, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache Nutch
provider_slug: apache-nutch
slug: apache-nutch-domain-security
source_filename: apache-nutch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 19:48:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cwiki.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 16:38:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-nutch/security/apache-nutch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web Crawler
- Indexing
- Search
- Apache
- Java
- Hadoop
- Open Source
---
