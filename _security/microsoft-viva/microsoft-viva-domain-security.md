---
api_specs:
- filename: microsoft-viva-employeeexperience-community-api-openapi.yml
  format: yaml
  label: Microsoft Viva Employee Experience.community API
  slug: microsoft-viva-employeeexperience-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-viva/openapi/microsoft-viva-employeeexperience-community-api-openapi.yml
- filename: microsoft-viva-employeeexperience-employeeexperience-api-openapi.yml
  format: yaml
  label: Microsoft Viva Employee Experience.employee Experience API
  slug: microsoft-viva-employeeexperience-employeeexperience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-viva/openapi/microsoft-viva-employeeexperience-employeeexperience-api-openapi.yml
- filename: microsoft-viva-employeeexperience-engagementasyncoperation-api-openapi.yml
  format: yaml
  label: Microsoft Viva Employee Experience.engagement Async Operation API
  slug: microsoft-viva-employeeexperience-engagementasyncoperation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-viva/openapi/microsoft-viva-employeeexperience-engagementasyncoperation-api-openapi.yml
- filename: microsoft-viva-employeeexperience-engagementrole-api-openapi.yml
  format: yaml
  label: Microsoft Viva Employee Experience.engagement Role API
  slug: microsoft-viva-employeeexperience-engagementrole-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-viva/openapi/microsoft-viva-employeeexperience-engagementrole-api-openapi.yml
- filename: microsoft-viva-employeeexperience-learningcourseactivity-api-openapi.yml
  format: yaml
  label: Microsoft Viva Employee Experience.learning Course Activity API
  slug: microsoft-viva-employeeexperience-learningcourseactivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-viva/openapi/microsoft-viva-employeeexperience-learningcourseactivity-api-openapi.yml
- filename: microsoft-viva-employeeexperience-learningprovider-api-openapi.yml
  format: yaml
  label: Microsoft Viva Employee Experience.learning Provider API
  slug: microsoft-viva-employeeexperience-learningprovider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-viva/openapi/microsoft-viva-employeeexperience-learningprovider-api-openapi.yml
- filename: microsoft-viva-me-employeeexperienceuser-api-openapi.yml
  format: yaml
  label: Microsoft Viva Me.employee Experience User API
  slug: microsoft-viva-me-employeeexperienceuser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-viva/openapi/microsoft-viva-me-employeeexperienceuser-api-openapi.yml
- filename: microsoft-viva-users-employeeexperienceuser-api-openapi.yml
  format: yaml
  label: Microsoft Viva Users.employee Experience User API
  slug: microsoft-viva-users-employeeexperienceuser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-viva/openapi/microsoft-viva-users-employeeexperienceuser-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "microsoft.com"
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: microsoft365.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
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
- cert_expires: Mar  8 12:03:06 2027 GMT
  host: www.microsoft365.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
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
name: Microsoft Viva Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Viva, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Viva
provider_slug: microsoft-viva
slug: microsoft-viva-domain-security
source_filename: microsoft-viva-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microsoft365.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 12:03:06 2027 GMT\n  hsts: null\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: microsoft365.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"microsoft.com\"\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-viva/security/microsoft-viva-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Employee Experience
- Insights
- Learning
- Microsoft
- Microsoft 365
---
