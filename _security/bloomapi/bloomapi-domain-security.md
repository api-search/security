---
api_specs:
- filename: bloomapi-audit-events-api-openapi.yml
  format: yaml
  label: BloomAPI Audit events API
  slug: bloomapi-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-audit-events-api-openapi.yml
- filename: bloomapi-campaigns-api-openapi.yml
  format: yaml
  label: BloomAPI Campaigns API
  slug: bloomapi-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-campaigns-api-openapi.yml
- filename: bloomapi-conversations-api-openapi.yml
  format: yaml
  label: BloomAPI Conversations API
  slug: bloomapi-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-conversations-api-openapi.yml
- filename: bloomapi-member-events-api-openapi.yml
  format: yaml
  label: BloomAPI Member events API
  slug: bloomapi-member-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-member-events-api-openapi.yml
- filename: bloomapi-members-api-openapi.yml
  format: yaml
  label: BloomAPI Members API
  slug: bloomapi-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-members-api-openapi.yml
- filename: bloomapi-messages-api-openapi.yml
  format: yaml
  label: BloomAPI Messages API
  slug: bloomapi-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-messages-api-openapi.yml
- filename: bloomapi-organization-api-openapi.yml
  format: yaml
  label: BloomAPI Organization API
  slug: bloomapi-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-organization-api-openapi.yml
- filename: bloomapi-participants-api-openapi.yml
  format: yaml
  label: BloomAPI Participants API
  slug: bloomapi-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-participants-api-openapi.yml
- filename: bloomapi-patient-conversations-api-openapi.yml
  format: yaml
  label: BloomAPI Patient conversations API
  slug: bloomapi-patient-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patient-conversations-api-openapi.yml
- filename: bloomapi-patient-imports-api-openapi.yml
  format: yaml
  label: BloomAPI Patient imports API
  slug: bloomapi-patient-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patient-imports-api-openapi.yml
- filename: bloomapi-patient-messages-api-openapi.yml
  format: yaml
  label: BloomAPI Patient messages API
  slug: bloomapi-patient-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patient-messages-api-openapi.yml
- filename: bloomapi-patients-api-openapi.yml
  format: yaml
  label: BloomAPI Patients API
  slug: bloomapi-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patients-api-openapi.yml
- filename: bloomapi-phone-numbers-api-openapi.yml
  format: yaml
  label: BloomAPI Phone numbers API
  slug: bloomapi-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-phone-numbers-api-openapi.yml
- filename: bloomapi-profile-api-openapi.yml
  format: yaml
  label: BloomAPI Profile API
  slug: bloomapi-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-profile-api-openapi.yml
- filename: bloomapi-reactions-api-openapi.yml
  format: yaml
  label: BloomAPI Reactions API
  slug: bloomapi-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-reactions-api-openapi.yml
- filename: bloomapi-teams-api-openapi.yml
  format: yaml
  label: BloomAPI Teams API
  slug: bloomapi-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-teams-api-openapi.yml
- filename: bloomapi-users-api-openapi.yml
  format: yaml
  label: BloomAPI Users API
  slug: bloomapi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-users-api-openapi.yml
- filename: bloomapi-workspaces-api-openapi.yml
  format: yaml
  label: BloomAPI Workspaces API
  slug: bloomapi-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-workspaces-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: bloomtext.com
  spf: true
hosts:
- cert_expires: Feb 21 21:31:10 2027 GMT
  host: www.bloomtext.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BloomAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BloomAPI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: BloomAPI
provider_slug: bloomapi
slug: bloomapi-domain-security
source_filename: bloomapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bloomtext.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:31:10 2027 GMT\n  hsts: false\ndomains:\n- domain: bloomtext.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bloomapi/security/bloomapi-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- HIPAA Texting
- Patient Communication
- Healthcare Messaging
- Team Messaging
- Broadcast SMS
- Video Visits
- Patient API
---
