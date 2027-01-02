---
api_specs:
- filename: adobe-captivate-learning-manager-webhooks-asyncapi.yml
  format: yaml
  label: Adobe Learning Manager Webhooks API
  slug: adobe-learning-manager-webhooks-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/adobe-captivate/asyncapi/adobe-captivate-learning-manager-webhooks-asyncapi.yml
- filename: adobe-captivate-account-api-openapi.yml
  format: yaml
  label: Adobe Captivate Account API
  slug: adobe-captivate-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-captivate/openapi/adobe-captivate-account-api-openapi.yml
- filename: adobe-captivate-badges-api-openapi.yml
  format: yaml
  label: Adobe Captivate Badges API
  slug: adobe-captivate-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-captivate/openapi/adobe-captivate-badges-api-openapi.yml
- filename: adobe-captivate-catalogs-api-openapi.yml
  format: yaml
  label: Adobe Captivate Catalogs API
  slug: adobe-captivate-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-captivate/openapi/adobe-captivate-catalogs-api-openapi.yml
- filename: adobe-captivate-certifications-api-openapi.yml
  format: yaml
  label: Adobe Captivate Certifications API
  slug: adobe-captivate-certifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-captivate/openapi/adobe-captivate-certifications-api-openapi.yml
- filename: adobe-captivate-enrollments-api-openapi.yml
  format: yaml
  label: Adobe Captivate Enrollments API
  slug: adobe-captivate-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-captivate/openapi/adobe-captivate-enrollments-api-openapi.yml
- filename: adobe-captivate-gamification-api-openapi.yml
  format: yaml
  label: Adobe Captivate Gamification API
  slug: adobe-captivate-gamification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-captivate/openapi/adobe-captivate-gamification-api-openapi.yml
- filename: adobe-captivate-jobs-api-openapi.yml
  format: yaml
  label: Adobe Captivate Jobs API
  slug: adobe-captivate-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-captivate/openapi/adobe-captivate-jobs-api-openapi.yml
- filename: adobe-captivate-learning-objects-api-openapi.yml
  format: yaml
  label: Adobe Captivate Learning Objects API
  slug: adobe-captivate-learning-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-captivate/openapi/adobe-captivate-learning-objects-api-openapi.yml
- filename: adobe-captivate-notifications-api-openapi.yml
  format: yaml
  label: Adobe Captivate Notifications API
  slug: adobe-captivate-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-captivate/openapi/adobe-captivate-notifications-api-openapi.yml
- filename: adobe-captivate-skills-api-openapi.yml
  format: yaml
  label: Adobe Captivate Skills API
  slug: adobe-captivate-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-captivate/openapi/adobe-captivate-skills-api-openapi.yml
- filename: adobe-captivate-user-groups-api-openapi.yml
  format: yaml
  label: Adobe Captivate User Groups API
  slug: adobe-captivate-user-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-captivate/openapi/adobe-captivate-user-groups-api-openapi.yml
- filename: adobe-captivate-users-api-openapi.yml
  format: yaml
  label: Adobe Captivate Users API
  slug: adobe-captivate-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-captivate/openapi/adobe-captivate-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adobe.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - facebook
  - github
  - google
  - miro
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: experienceleague.adobe.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 23 23:59:59 2027 GMT
  host: business.adobe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 23 23:59:59 2027 GMT
  host: helpx.adobe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Adobe Captivate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adobe Captivate, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Adobe Captivate
provider_slug: adobe-captivate
slug: adobe-captivate-domain-security
source_filename: adobe-captivate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: experienceleague.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: business.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: null\n- host: helpx.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: adobe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - facebook\n  - github\n  - google\n  - miro\n  - openai\n  - postman\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adobe-captivate/security/adobe-captivate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authoring
- Education
- E-Learning
- LMS
- SCORM
- Training
- xAPI
---
