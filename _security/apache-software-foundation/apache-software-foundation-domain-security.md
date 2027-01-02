---
api_specs:
- filename: apache-software-foundation-committees-api-openapi.yml
  format: yaml
  label: Apache Software Foundation Committees API
  slug: apache-software-foundation-committees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-software-foundation/openapi/apache-software-foundation-committees-api-openapi.yml
- filename: apache-software-foundation-groups-api-openapi.yml
  format: yaml
  label: Apache Software Foundation Groups API
  slug: apache-software-foundation-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-software-foundation/openapi/apache-software-foundation-groups-api-openapi.yml
- filename: apache-software-foundation-icla-api-openapi.yml
  format: yaml
  label: Apache Software Foundation ICLA API
  slug: apache-software-foundation-icla-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-software-foundation/openapi/apache-software-foundation-icla-api-openapi.yml
- filename: apache-software-foundation-members-api-openapi.yml
  format: yaml
  label: Apache Software Foundation Members API
  slug: apache-software-foundation-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-software-foundation/openapi/apache-software-foundation-members-api-openapi.yml
- filename: apache-software-foundation-people-api-openapi.yml
  format: yaml
  label: Apache Software Foundation People API
  slug: apache-software-foundation-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-software-foundation/openapi/apache-software-foundation-people-api-openapi.yml
- filename: apache-software-foundation-podlings-api-openapi.yml
  format: yaml
  label: Apache Software Foundation Podlings API
  slug: apache-software-foundation-podlings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-software-foundation/openapi/apache-software-foundation-podlings-api-openapi.yml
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
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: www.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 15:43:53 2027 GMT
  host: projects.apache.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 08:19:31 2027 GMT
  host: whimsy.apache.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Apache Software Foundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache Software Foundation, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache Software Foundation
provider_slug: apache-software-foundation
slug: apache-software-foundation-domain-security
source_filename: apache-software-foundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: projects.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 15:43:53 2027 GMT\n  hsts: false\n- host: whimsy.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 08:19:31 2027 GMT\n  hsts: false\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n\
  \  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-software-foundation/security/apache-software-foundation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ASF
- Open Source
- Governance
- Project
- Apache
- Foundations
- Software
---
