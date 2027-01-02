---
api_specs:
- filename: ansible-roles-ansible-galaxy-roles-collections-api-api-openapi.yml
  format: yaml
  label: Ansible Roles Ansible Galaxy Roles & Collections API
  slug: ansible-roles-ansible-galaxy-roles-collections-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-roles/openapi/ansible-roles-ansible-galaxy-roles-collections-api-api-openapi.yml
- filename: ansible-roles-collections-api-openapi.yml
  format: yaml
  label: Ansible Roles Collections API
  slug: ansible-roles-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-roles/openapi/ansible-roles-collections-api-openapi.yml
- filename: ansible-roles-imports-api-openapi.yml
  format: yaml
  label: Ansible Roles Imports API
  slug: ansible-roles-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-roles/openapi/ansible-roles-imports-api-openapi.yml
- filename: ansible-roles-namespaces-api-openapi.yml
  format: yaml
  label: Ansible Roles Namespaces API
  slug: ansible-roles-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-roles/openapi/ansible-roles-namespaces-api-openapi.yml
- filename: ansible-roles-roles-api-openapi.yml
  format: yaml
  label: Ansible Roles API
  slug: ansible-roles-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-roles/openapi/ansible-roles-roles-api-openapi.yml
- filename: ansible-roles-sync-api-openapi.yml
  format: yaml
  label: Ansible Roles Sync API
  slug: ansible-roles-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-roles/openapi/ansible-roles-sync-api-openapi.yml
- filename: ansible-roles-users-api-openapi.yml
  format: yaml
  label: Ansible Roles Users API
  slug: ansible-roles-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ansible-roles/openapi/ansible-roles-users-api-openapi.yml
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
  - 0 iodef "mailto:it-cert-admin@redhat.com"
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: redhat.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - slack
hosts:
- cert_expires: Mar 15 19:58:30 2027 GMT
  host: ansible.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 12:35:21 2027 GMT
  host: galaxy.ansible.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: console.redhat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ansible Roles Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ansible Roles, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ansible Roles
provider_slug: ansible-roles
slug: ansible-roles-domain-security
source_filename: ansible-roles-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ansible.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 19:58:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: galaxy.ansible.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:35:21 2027 GMT\n  hsts: false\n- host: console.redhat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ansible.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: redhat.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:it-cert-admin@redhat.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ansible-roles/security/ansible-roles-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Ansible
- Automation
- Collection
- Configuration Management
- DevOps
- Infrastructure as Code
- Roles
---
