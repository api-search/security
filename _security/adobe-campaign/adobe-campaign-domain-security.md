---
api_specs:
- filename: adobe-campaign-custom-resources-api-openapi.yml
  format: yaml
  label: Adobe Campaign Custom Resources API
  slug: adobe-campaign-custom-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-custom-resources-api-openapi.yml
- filename: adobe-campaign-data-management-api-openapi.yml
  format: yaml
  label: Adobe Campaign Data Management API
  slug: adobe-campaign-data-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-data-management-api-openapi.yml
- filename: adobe-campaign-delivery-api-openapi.yml
  format: yaml
  label: Adobe Campaign Delivery API
  slug: adobe-campaign-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-delivery-api-openapi.yml
- filename: adobe-campaign-marketing-history-api-openapi.yml
  format: yaml
  label: Adobe Campaign Marketing History API
  slug: adobe-campaign-marketing-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-marketing-history-api-openapi.yml
- filename: adobe-campaign-metadata-api-openapi.yml
  format: yaml
  label: Adobe Campaign Metadata API
  slug: adobe-campaign-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-metadata-api-openapi.yml
- filename: adobe-campaign-organizational-units-api-openapi.yml
  format: yaml
  label: Adobe Campaign Organizational Units API
  slug: adobe-campaign-organizational-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-organizational-units-api-openapi.yml
- filename: adobe-campaign-privacy-api-openapi.yml
  format: yaml
  label: Adobe Campaign Privacy API
  slug: adobe-campaign-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-privacy-api-openapi.yml
- filename: adobe-campaign-profileandservices-api-openapi.yml
  format: yaml
  label: Adobe Campaign ProfileAndServices API
  slug: adobe-campaign-profileandservices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-profileandservices-api-openapi.yml
- filename: adobe-campaign-profiles-api-openapi.yml
  format: yaml
  label: Adobe Campaign Profiles API
  slug: adobe-campaign-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-profiles-api-openapi.yml
- filename: adobe-campaign-query-definition-api-openapi.yml
  format: yaml
  label: Adobe Campaign Query Definition API
  slug: adobe-campaign-query-definition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-query-definition-api-openapi.yml
- filename: adobe-campaign-real-time-events-api-openapi.yml
  format: yaml
  label: Adobe Campaign Real-Time Events API
  slug: adobe-campaign-real-time-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-real-time-events-api-openapi.yml
- filename: adobe-campaign-session-management-api-openapi.yml
  format: yaml
  label: Adobe Campaign Session Management API
  slug: adobe-campaign-session-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-session-management-api-openapi.yml
- filename: adobe-campaign-subscription-api-openapi.yml
  format: yaml
  label: Adobe Campaign Subscription API
  slug: adobe-campaign-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-subscription-api-openapi.yml
- filename: adobe-campaign-subscriptions-api-openapi.yml
  format: yaml
  label: Adobe Campaign Subscriptions API
  slug: adobe-campaign-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-subscriptions-api-openapi.yml
- filename: adobe-campaign-transactional-messages-api-openapi.yml
  format: yaml
  label: Adobe Campaign Transactional Messages API
  slug: adobe-campaign-transactional-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-transactional-messages-api-openapi.yml
- filename: adobe-campaign-workflow-api-openapi.yml
  format: yaml
  label: Adobe Campaign Workflow API
  slug: adobe-campaign-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-workflow-api-openapi.yml
- filename: adobe-campaign-workflows-api-openapi.yml
  format: yaml
  label: Adobe Campaign Workflows API
  slug: adobe-campaign-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-campaign/openapi/adobe-campaign-workflows-api-openapi.yml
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
- cert_expires: May 23 23:59:59 2027 GMT
  host: www.adobe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 23:59:59 2027 GMT
  host: developer.adobe.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 16 20:02:48 2027 GMT
  host: opensource.adobe.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Adobe Campaign Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adobe Campaign, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Adobe Campaign
provider_slug: adobe-campaign
slug: adobe-campaign-domain-security
source_filename: adobe-campaign-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: null\n- host: developer.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: opensource.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 16 20:02:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: adobe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - facebook\n  - github\n  - google\n  - miro\n  - openai\n  - postman\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adobe-campaign/security/adobe-campaign-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Campaign Management
- Customer Experience
- Email Marketing
- Marketing Automation
- Multi-Channel Marketing
- Transactional Messaging
- Customer Data
- Adobe Experience Cloud
- SMS
- Push Notifications
- Workflow Automation
- Privacy
---
