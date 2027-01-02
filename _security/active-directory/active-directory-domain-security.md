---
api_specs:
- filename: active-directory-app-role-assignments-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory App Role Assignments API
  slug: active-directory-app-role-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-app-role-assignments-api-openapi.yml
- filename: active-directory-applications-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Applications API
  slug: active-directory-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-applications-api-openapi.yml
- filename: active-directory-members-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Members API
  slug: active-directory-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-members-api-openapi.yml
- filename: active-directory-owners-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Owners API
  slug: active-directory-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-owners-api-openapi.yml
- filename: active-directory-service-principals-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Service Principals API
  slug: active-directory-service-principals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-service-principals-api-openapi.yml
- filename: active-directory-users-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Users API
  slug: active-directory-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-users-api-openapi.yml
- filename: active-directory-directory-roles-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Roles API
  slug: microsoft-active-directory-directory-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-directory-roles-api-openapi.yml
- filename: active-directory-groups-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Groups API
  slug: active-directory-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-groups-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 19:07:52 2027 GMT
  host: developer.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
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
name: Microsoft Active Directory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Active Directory, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Active Directory
provider_slug: active-directory
slug: active-directory-domain-security
source_filename: active-directory-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: developer.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 19:07:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/active-directory/security/active-directory-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Active Directory
- Authentication
- Authorization
- Directory Services
- Identity and Access Management
- Microsoft Entra
- Zero Trust
---
