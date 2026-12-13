---
api_specs:
- filename: pushary-com-account-api-openapi.yml
  format: yaml
  label: Pushary Account API
  slug: pushary-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-account-api-openapi.yml
- filename: pushary-com-agents-api-openapi.yml
  format: yaml
  label: Pushary Agents API
  slug: pushary-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-agents-api-openapi.yml
- filename: pushary-com-authorization-api-openapi.yml
  format: yaml
  label: Pushary Authorization API
  slug: pushary-com-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-authorization-api-openapi.yml
- filename: pushary-com-campaigns-api-openapi.yml
  format: yaml
  label: Pushary Campaigns API
  slug: pushary-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-campaigns-api-openapi.yml
- filename: pushary-com-decisions-api-openapi.yml
  format: yaml
  label: Pushary Decisions API
  slug: pushary-com-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-decisions-api-openapi.yml
- filename: pushary-com-enrollment-api-openapi.yml
  format: yaml
  label: Pushary Enrollment API
  slug: pushary-com-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-enrollment-api-openapi.yml
- filename: pushary-com-flows-api-openapi.yml
  format: yaml
  label: Pushary Flows API
  slug: pushary-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-flows-api-openapi.yml
- filename: pushary-com-keys-api-openapi.yml
  format: yaml
  label: Pushary Keys API
  slug: pushary-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-keys-api-openapi.yml
- filename: pushary-com-notifications-api-openapi.yml
  format: yaml
  label: Pushary Notifications API
  slug: pushary-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-notifications-api-openapi.yml
- filename: pushary-com-subscribers-api-openapi.yml
  format: yaml
  label: Pushary Subscribers API
  slug: pushary-com-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-subscribers-api-openapi.yml
- filename: pushary-com-templates-api-openapi.yml
  format: yaml
  label: Pushary Templates API
  slug: pushary-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-templates-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: pushary.com
  spf: true
hosts:
- cert_expires: Jan 28 01:04:56 2027 GMT
  host: pushary.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pushary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pushary, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pushary
provider_slug: pushary-com
slug: pushary-com-domain-security
source_filename: pushary-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pushary.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 01:04:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pushary.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pushary-com/security/pushary-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Automation
- Developer Tools
- Security
- Software-as-a-Service
---
