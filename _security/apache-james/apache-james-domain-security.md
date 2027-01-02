---
api_specs:
- filename: apache-james-domains-api-openapi.yml
  format: yaml
  label: Apache James Domains API
  slug: apache-james-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-james/openapi/apache-james-domains-api-openapi.yml
- filename: apache-james-mailboxes-api-openapi.yml
  format: yaml
  label: Apache James Mailboxes API
  slug: apache-james-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-james/openapi/apache-james-mailboxes-api-openapi.yml
- filename: apache-james-mailqueues-api-openapi.yml
  format: yaml
  label: Apache James MailQueues API
  slug: apache-james-mailqueues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-james/openapi/apache-james-mailqueues-api-openapi.yml
- filename: apache-james-mailrepositories-api-openapi.yml
  format: yaml
  label: Apache James MailRepositories API
  slug: apache-james-mailrepositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-james/openapi/apache-james-mailrepositories-api-openapi.yml
- filename: apache-james-quotas-api-openapi.yml
  format: yaml
  label: Apache James Quotas API
  slug: apache-james-quotas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-james/openapi/apache-james-quotas-api-openapi.yml
- filename: apache-james-tasks-api-openapi.yml
  format: yaml
  label: Apache James Tasks API
  slug: apache-james-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-james/openapi/apache-james-tasks-api-openapi.yml
- filename: apache-james-users-api-openapi.yml
  format: yaml
  label: Apache James Users API
  slug: apache-james-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-james/openapi/apache-james-users-api-openapi.yml
- filename: apache-james-health-check-api-openapi.yml
  format: yaml
  label: Apache James Health Check API
  slug: apache-james-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-james/openapi/apache-james-health-check-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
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
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: www.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: james.apache.org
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
name: Apache James Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache James, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache James
provider_slug: apache-james
slug: apache-james-domain-security
source_filename: apache-james-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: james.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-james/security/apache-james-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- IMAP
- Java
- JMAP
- Mail Server
- Open Source
- SMTP
---
