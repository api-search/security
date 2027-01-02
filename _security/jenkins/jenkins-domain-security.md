---
api_specs:
- filename: jenkins-computer-api-openapi.yml
  format: yaml
  label: Jenkins Computer API
  slug: jenkins-computer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jenkins/openapi/jenkins-computer-api-openapi.yml
- filename: jenkins-jobs-api-openapi.yml
  format: yaml
  label: Jenkins Jobs API
  slug: jenkins-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jenkins/openapi/jenkins-jobs-api-openapi.yml
- filename: jenkins-queue-api-openapi.yml
  format: yaml
  label: Jenkins Queue API
  slug: jenkins-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jenkins/openapi/jenkins-queue-api-openapi.yml
- filename: jenkins-server-api-openapi.yml
  format: yaml
  label: Jenkins Server API
  slug: jenkins-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jenkins/openapi/jenkins-server-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jenkins.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 19:07:34 2027 GMT
  host: www.jenkins.io
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jenkins Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jenkins, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Jenkins
provider_slug: jenkins
slug: jenkins-domain-security
source_filename: jenkins-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jenkins.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 15 19:07:34 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: jenkins.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jenkins/security/jenkins-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Automation
- Build Server
- CI/CD
- Continuous Delivery
- Continuous Integration
- DevOps
- Open Source
- Remote Access API
---
