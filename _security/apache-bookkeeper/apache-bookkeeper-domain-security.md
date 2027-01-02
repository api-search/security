---
api_specs:
- filename: apache-bookkeeper-auto-recovery-api-openapi.yml
  format: yaml
  label: Apache BookKeeper Auto Recovery API
  slug: apache-bookkeeper-auto-recovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-bookkeeper/openapi/apache-bookkeeper-auto-recovery-api-openapi.yml
- filename: apache-bookkeeper-bookies-api-openapi.yml
  format: yaml
  label: Apache BookKeeper Bookies API
  slug: apache-bookkeeper-bookies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-bookkeeper/openapi/apache-bookkeeper-bookies-api-openapi.yml
- filename: apache-bookkeeper-configuration-api-openapi.yml
  format: yaml
  label: Apache BookKeeper Configuration API
  slug: apache-bookkeeper-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-bookkeeper/openapi/apache-bookkeeper-configuration-api-openapi.yml
- filename: apache-bookkeeper-ledgers-api-openapi.yml
  format: yaml
  label: Apache BookKeeper Ledgers API
  slug: apache-bookkeeper-ledgers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-bookkeeper/openapi/apache-bookkeeper-ledgers-api-openapi.yml
- filename: apache-bookkeeper-monitoring-api-openapi.yml
  format: yaml
  label: Apache BookKeeper Monitoring API
  slug: apache-bookkeeper-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-bookkeeper/openapi/apache-bookkeeper-monitoring-api-openapi.yml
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
  host: bookkeeper.apache.org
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
name: Apache BookKeeper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache BookKeeper, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache BookKeeper
provider_slug: apache-bookkeeper
slug: apache-bookkeeper-domain-security
source_filename: apache-bookkeeper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: bookkeeper.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-bookkeeper/security/apache-bookkeeper-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache
- Distributed Systems
- Log Storage
- Open Source
- Storage
- Streaming
---
