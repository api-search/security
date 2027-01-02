---
api_specs:
- filename: ansible-playbooks-auth-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Auth API
  slug: ansible-playbooks-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-auth-api-openapi.yml
- filename: ansible-playbooks-credentials-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Credentials API
  slug: ansible-playbooks-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-credentials-api-openapi.yml
- filename: ansible-playbooks-hosts-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Hosts API
  slug: ansible-playbooks-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-hosts-api-openapi.yml
- filename: ansible-playbooks-inventories-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Inventories API
  slug: ansible-playbooks-inventories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-inventories-api-openapi.yml
- filename: ansible-playbooks-job-templates-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Job Templates API
  slug: ansible-playbooks-job-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-job-templates-api-openapi.yml
- filename: ansible-playbooks-jobs-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Jobs API
  slug: ansible-playbooks-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-jobs-api-openapi.yml
- filename: ansible-playbooks-organizations-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Organizations API
  slug: ansible-playbooks-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-organizations-api-openapi.yml
- filename: ansible-playbooks-projects-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Projects API
  slug: ansible-playbooks-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-projects-api-openapi.yml
- filename: ansible-playbooks-schedules-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Schedules API
  slug: ansible-playbooks-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-schedules-api-openapi.yml
- filename: ansible-playbooks-users-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Users API
  slug: ansible-playbooks-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-users-api-openapi.yml
- filename: ansible-playbooks-workflow-job-templates-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Workflow Job Templates API
  slug: ansible-playbooks-workflow-job-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-workflow-job-templates-api-openapi.yml
- filename: ansible-playbooks-workflow-jobs-api-openapi.yml
  format: yaml
  label: Ansible Playbooks Workflow Jobs API
  slug: ansible-playbooks-workflow-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-playbooks/openapi/ansible-playbooks-workflow-jobs-api-openapi.yml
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
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readthedocs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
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
- cert_expires: Feb 20 14:17:17 2027 GMT
  host: ansible-runner.readthedocs.io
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
name: Ansible Playbooks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ansible Playbooks, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ansible Playbooks
provider_slug: ansible-playbooks
slug: ansible-playbooks-domain-security
source_filename: ansible-playbooks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ansible.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 19:58:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ansible.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:51:37 2027 GMT\n  hsts: false\n- host: ansible-runner.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: false\ndomains:\n- domain: ansible.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readthedocs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ansible-playbooks/security/ansible-playbooks-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Ansible
- Automation
- Configuration Management
- DevOps
- Infrastructure as Code
- Orchestration
- Playbooks
---
