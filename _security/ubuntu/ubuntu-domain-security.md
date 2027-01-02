---
api_specs:
- filename: ubuntu-bugs-api-openapi.yml
  format: yaml
  label: Ubuntu Bugs API
  slug: ubuntu-bugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubuntu/openapi/ubuntu-bugs-api-openapi.yml
- filename: ubuntu-categories-api-openapi.yml
  format: yaml
  label: Ubuntu Categories API
  slug: ubuntu-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubuntu/openapi/ubuntu-categories-api-openapi.yml
- filename: ubuntu-distributions-api-openapi.yml
  format: yaml
  label: Ubuntu Distributions API
  slug: ubuntu-distributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubuntu/openapi/ubuntu-distributions-api-openapi.yml
- filename: ubuntu-info-api-openapi.yml
  format: yaml
  label: Ubuntu Info API
  slug: ubuntu-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubuntu/openapi/ubuntu-info-api-openapi.yml
- filename: ubuntu-metrics-api-openapi.yml
  format: yaml
  label: Ubuntu Metrics API
  slug: ubuntu-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubuntu/openapi/ubuntu-metrics-api-openapi.yml
- filename: ubuntu-notices-api-openapi.yml
  format: yaml
  label: Ubuntu Notices API
  slug: ubuntu-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubuntu/openapi/ubuntu-notices-api-openapi.yml
- filename: ubuntu-packages-api-openapi.yml
  format: yaml
  label: Ubuntu Packages API
  slug: ubuntu-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubuntu/openapi/ubuntu-packages-api-openapi.yml
- filename: ubuntu-people-api-openapi.yml
  format: yaml
  label: Ubuntu People API
  slug: ubuntu-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubuntu/openapi/ubuntu-people-api-openapi.yml
- filename: ubuntu-projects-api-openapi.yml
  format: yaml
  label: Ubuntu Projects API
  slug: ubuntu-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubuntu/openapi/ubuntu-projects-api-openapi.yml
- filename: ubuntu-refresh-api-openapi.yml
  format: yaml
  label: Ubuntu Refresh API
  slug: ubuntu-refresh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubuntu/openapi/ubuntu-refresh-api-openapi.yml
- filename: ubuntu-search-api-openapi.yml
  format: yaml
  label: Ubuntu Search API
  slug: ubuntu-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubuntu/openapi/ubuntu-search-api-openapi.yml
- filename: ubuntu-cves-api-openapi.yml
  format: yaml
  label: Ubuntu CV Es API
  slug: ubuntu-cves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubuntu/openapi/ubuntu-cves-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 issue "letsencrypt.org; accounturi=https://acme-v01.api.letsencrypt.org/acme/reg/32541290"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:is-admin@canonical.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ubuntu.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 issue "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:is-admin@canonical.com"
  - 0 issue "letsencrypt.org; accounturi=https://acme-v01.api.letsencrypt.org/acme/reg/32541290"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: canonical.com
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
  - google
  - miro
  - stripe
hosts:
- cert_expires: Mar  1 03:49:31 2027 GMT
  host: ubuntu.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 01:01:27 2027 GMT
  host: contracts.canonical.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 11 05:21:32 2027 GMT
  host: archive.ubuntu.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ubuntu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ubuntu, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ubuntu
provider_slug: ubuntu
slug: ubuntu-domain-security
source_filename: ubuntu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ubuntu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 03:49:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: contracts.canonical.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:01:27 2027 GMT\n  hsts: null\n- host: archive.ubuntu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 05:21:32 2027 GMT\n  hsts: null\ndomains:\n- domain: ubuntu.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"letsencrypt.org; accounturi=https://acme-v01.api.letsencrypt.org/acme/reg/32541290\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:is-admin@canonical.com\"\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: canonical.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:is-admin@canonical.com\"\n  - 0 issue \"letsencrypt.org; accounturi=https://acme-v01.api.letsencrypt.org/acme/reg/32541290\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ubuntu/security/ubuntu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud
- Containers
- DevOps
- Enterprise
- Linux
- Security
- Ubuntu
- Package Management
- Open Source
---
