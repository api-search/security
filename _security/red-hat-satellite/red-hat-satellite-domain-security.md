---
api_specs:
- filename: red-hat-satellite-content-views-api-openapi.yml
  format: yaml
  label: Red Hat Satellite Content Views API
  slug: red-hat-satellite-content-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-satellite/openapi/red-hat-satellite-content-views-api-openapi.yml
- filename: red-hat-satellite-hosts-api-openapi.yml
  format: yaml
  label: Red Hat Satellite Hosts API
  slug: red-hat-satellite-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-satellite/openapi/red-hat-satellite-hosts-api-openapi.yml
- filename: red-hat-satellite-lifecycle-environments-api-openapi.yml
  format: yaml
  label: Red Hat Satellite Lifecycle Environments API
  slug: red-hat-satellite-lifecycle-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-satellite/openapi/red-hat-satellite-lifecycle-environments-api-openapi.yml
- filename: red-hat-satellite-organizations-api-openapi.yml
  format: yaml
  label: Red Hat Satellite Organizations API
  slug: red-hat-satellite-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-satellite/openapi/red-hat-satellite-organizations-api-openapi.yml
- filename: red-hat-satellite-subscriptions-api-openapi.yml
  format: yaml
  label: Red Hat Satellite Subscriptions API
  slug: red-hat-satellite-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-satellite/openapi/red-hat-satellite-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:it-cert-admin@redhat.com"
  - 0 issue "amazontrust.com"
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
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.redhat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: access.redhat.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  6 23:59:59 2027 GMT
  host: docs.redhat.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Red Hat Satellite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Red Hat Satellite, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Red Hat Satellite
provider_slug: red-hat-satellite
slug: red-hat-satellite-domain-security
source_filename: red-hat-satellite-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.redhat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: access.redhat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: docs.redhat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: redhat.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:it-cert-admin@redhat.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n\
  \  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/red-hat-satellite/security/red-hat-satellite-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Configuration Management
- Lifecycle Management
- Patch Management
- Subscription Management
- Systems Management
---
