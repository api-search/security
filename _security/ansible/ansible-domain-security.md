---
api_specs:
- filename: ansible-auth-api-openapi.yml
  format: yaml
  label: Ansible Auth API
  slug: ansible-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-auth-api-openapi.yml
- filename: ansible-credentials-api-openapi.yml
  format: yaml
  label: Ansible Credentials API
  slug: ansible-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-credentials-api-openapi.yml
- filename: ansible-hosts-api-openapi.yml
  format: yaml
  label: Ansible Hosts API
  slug: ansible-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-hosts-api-openapi.yml
- filename: ansible-inventories-api-openapi.yml
  format: yaml
  label: Ansible Inventories API
  slug: ansible-inventories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-inventories-api-openapi.yml
- filename: ansible-job-templates-api-openapi.yml
  format: yaml
  label: Ansible Job Templates API
  slug: ansible-job-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-job-templates-api-openapi.yml
- filename: ansible-jobs-api-openapi.yml
  format: yaml
  label: Ansible Jobs API
  slug: ansible-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-jobs-api-openapi.yml
- filename: ansible-organizations-api-openapi.yml
  format: yaml
  label: Ansible Organizations API
  slug: ansible-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-organizations-api-openapi.yml
- filename: ansible-projects-api-openapi.yml
  format: yaml
  label: Ansible Projects API
  slug: ansible-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-projects-api-openapi.yml
- filename: ansible-schedules-api-openapi.yml
  format: yaml
  label: Ansible Schedules API
  slug: ansible-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-schedules-api-openapi.yml
- filename: ansible-users-api-openapi.yml
  format: yaml
  label: Ansible Users API
  slug: ansible-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-users-api-openapi.yml
- filename: ansible-workflow-job-templates-api-openapi.yml
  format: yaml
  label: Ansible Workflow Job Templates API
  slug: ansible-workflow-job-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-workflow-job-templates-api-openapi.yml
- filename: ansible-workflow-jobs-api-openapi.yml
  format: yaml
  label: Ansible Workflow Jobs API
  slug: ansible-workflow-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible/openapi/ansible-workflow-jobs-api-openapi.yml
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
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: www.ansible.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ansible Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ansible, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ansible
provider_slug: ansible
slug: ansible-domain-security
source_filename: ansible-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ansible.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 19:58:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.ansible.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ansible.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:51:37 2027 GMT\n  hsts: false\ndomains:\n- domain: ansible.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ansible/security/ansible-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Ansible
- Automation
- Configuration Management
- DevOps
- Infrastructure as Code
- Open Source
- Orchestration
- Red Hat
---
