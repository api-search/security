---
api_specs:
- filename: microsoft-azure-notification-hubs-hubs-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Hubs API
  slug: microsoft-azure-notification-hubs-hubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-hubs-api-openapi.yml
- filename: microsoft-azure-notification-hubs-namespaces-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Namespaces API
  slug: microsoft-azure-notification-hubs-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-namespaces-api-openapi.yml
- filename: microsoft-azure-notification-hubs-operations-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Operations API
  slug: microsoft-azure-notification-hubs-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-operations-api-openapi.yml
- filename: microsoft-azure-notification-hubs-installations-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Installations API
  slug: microsoft-azure-notification-hubs-installations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-installations-api-openapi.yml
- filename: microsoft-azure-notification-hubs-notifications-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Notifications API
  slug: microsoft-azure-notification-hubs-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-notifications-api-openapi.yml
- filename: microsoft-azure-notification-hubs-registrations-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Registrations API
  slug: microsoft-azure-notification-hubs-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-registrations-api-openapi.yml
- filename: microsoft-azure-notification-hubs-private-link-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Private Link API
  slug: microsoft-azure-notification-hubs-private-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-private-link-api-openapi.yml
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
  domain: azure.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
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
- cert_expires: Mar  8 17:01:23 2027 GMT
  host: portal.azure.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 19:05:38 2027 GMT
  host: azure.microsoft.com
  hsts: null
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
name: Azure Notification Hubs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Azure Notification Hubs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Azure Notification Hubs
provider_slug: microsoft-azure-notification-hubs
slug: microsoft-azure-notification-hubs-domain-security
source_filename: microsoft-azure-notification-hubs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: portal.azure.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:01:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: azure.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 19:05:38 2027 GMT\n  hsts: null\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: azure.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n \
  \   checked: '2026-12-17'\n    published: false\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-notification-hubs/security/microsoft-azure-notification-hubs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cross-Platform
- Messaging
- Mobile
- Notification
- Push Notifications
---
