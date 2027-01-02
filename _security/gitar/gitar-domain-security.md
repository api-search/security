---
api_specs:
- filename: gitar-gitlab-mr-status-api-openapi.yml
  format: yaml
  label: Gitar GitLab MR Status API
  slug: gitar-gitlab-mr-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitar/openapi/gitar-gitlab-mr-status-api-openapi.yml
- filename: gitar-gitlab-projects-api-openapi.yml
  format: yaml
  label: Gitar GitLab Projects API
  slug: gitar-gitlab-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitar/openapi/gitar-gitlab-projects-api-openapi.yml
- filename: gitar-installation-health-api-openapi.yml
  format: yaml
  label: Gitar Installation Health API
  slug: gitar-installation-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitar/openapi/gitar-installation-health-api-openapi.yml
- filename: gitar-organizations-api-openapi.yml
  format: yaml
  label: Gitar Organizations API
  slug: gitar-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitar/openapi/gitar-organizations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:infra@sonarsource.com"
  - 0 issuewild "awstrust.com"
  - 0 issue "amazonaws.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "awstrust.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gitar.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - slack
hosts:
- cert_expires: Feb 11 20:51:49 2027 GMT
  host: gitar.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 13:47:53 2027 GMT
  host: docs.gitar.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: api.gitar.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gitar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gitar, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gitar
provider_slug: gitar
slug: gitar-domain-security
source_filename: gitar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gitar.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 20:51:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.gitar.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 13:47:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.gitar.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: gitar.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:infra@sonarsource.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"awstrust.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gitar/security/gitar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Developer Tools
- Code Review
- CI/CD
- Code Quality
- Artificial Intelligence
- Developer Productivity
- Automation
---
