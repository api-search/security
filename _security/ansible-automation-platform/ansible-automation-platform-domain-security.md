---
api_specs:
- filename: ansible-automation-platform-inventories-api-openapi.yml
  format: yaml
  label: Ansible Automation Platform Inventories API
  slug: ansible-automation-platform-inventories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-automation-platform/openapi/ansible-automation-platform-inventories-api-openapi.yml
- filename: ansible-automation-platform-job-templates-api-openapi.yml
  format: yaml
  label: Ansible Automation Platform Job Templates API
  slug: ansible-automation-platform-job-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-automation-platform/openapi/ansible-automation-platform-job-templates-api-openapi.yml
- filename: ansible-automation-platform-jobs-api-openapi.yml
  format: yaml
  label: Ansible Automation Platform Jobs API
  slug: ansible-automation-platform-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-automation-platform/openapi/ansible-automation-platform-jobs-api-openapi.yml
- filename: ansible-automation-platform-projects-api-openapi.yml
  format: yaml
  label: Ansible Automation Platform Projects API
  slug: ansible-automation-platform-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-automation-platform/openapi/ansible-automation-platform-projects-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ansible.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 15 19:58:30 2027 GMT
  host: ansible.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 09:51:37 2027 GMT
  host: docs.ansible.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 12:35:21 2027 GMT
  host: galaxy.ansible.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ansible Automation Platform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ansible Automation Platform, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ansible Automation Platform
provider_slug: ansible-automation-platform
slug: ansible-automation-platform-domain-security
source_filename: ansible-automation-platform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ansible.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 19:58:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ansible.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:51:37 2027 GMT\n  hsts: false\n- host: galaxy.ansible.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:35:21 2027 GMT\n  hsts: null\ndomains:\n- domain: ansible.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ansible-automation-platform/security/ansible-automation-platform-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Automation
- Configuration Management
- DevOps
- Infrastructure as Code
- Orchestration
---
