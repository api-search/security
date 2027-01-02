---
api_specs:
- filename: google-cloud-sql-databases-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Databases API
  slug: google-cloud-sql-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-databases-api-openapi.yml
- filename: google-cloud-sql-instances-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Instances API
  slug: google-cloud-sql-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-instances-api-openapi.yml
- filename: google-cloud-sql-users-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Users API
  slug: google-cloud-sql-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-users-api-openapi.yml
- filename: google-cloud-sql-backups-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Cloud Sql Backups API
  slug: google-cloud-sql-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-backups-api-openapi.yml
- filename: google-cloud-sql-connect-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Cloud Sql Connect API
  slug: google-cloud-sql-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-connect-api-openapi.yml
- filename: google-cloud-sql-flags-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Cloud Sql Flags API
  slug: google-cloud-sql-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-flags-api-openapi.yml
- filename: google-cloud-sql-operations-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Cloud Sql Operations API
  slug: google-cloud-sql-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-operations-api-openapi.yml
- filename: google-cloud-sql-projects-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Cloud Sql Projects API
  slug: google-cloud-sql-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-projects-api-openapi.yml
- filename: google-cloud-sql-tiers-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Cloud Sql Tiers API
  slug: google-cloud-sql-tiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-tiers-api-openapi.yml
- filename: google-cloud-sql-backupruns-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Backup Runs API
  slug: google-cloud-sql-backupruns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-backupruns-api-openapi.yml
- filename: google-cloud-sql-bluegreendeployments-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Blue Green Deployments API
  slug: google-cloud-sql-bluegreendeployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-bluegreendeployments-api-openapi.yml
- filename: google-cloud-sql-sslcerts-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Ssl Certs API
  slug: google-cloud-sql-sslcerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-sslcerts-api-openapi.yml
- filename: google-cloud-sql-workloadcaptures-api-openapi.yml
  format: yaml
  label: Google Cloud SQL Workload Captures API
  slug: google-cloud-sql-workloadcaptures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-sql/openapi/google-cloud-sql-workloadcaptures-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: google.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: googleapis.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 22 08:34:08 2027 GMT
  host: cloud.google.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:36:04 2027 GMT
  host: sqladmin.googleapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Google Cloud SQL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Google Cloud SQL, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Google Cloud SQL
provider_slug: google-cloud-sql
slug: google-cloud-sql-domain-security
source_filename: google-cloud-sql-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cloud.google.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sqladmin.googleapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:36:04 2027 GMT\n  hsts: null\ndomains:\n- domain: google.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: googleapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\
  \n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-sql/security/google-cloud-sql-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- Google Cloud
- MySQL
- PostgreSQL
- Relational
- SQL
---
