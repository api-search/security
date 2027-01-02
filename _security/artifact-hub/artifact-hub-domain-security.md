---
api_specs:
- filename: artifact-hub-organizations-api-openapi.yml
  format: yaml
  label: Artifact Hub Organizations API
  slug: artifact-hub-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifact-hub/openapi/artifact-hub-organizations-api-openapi.yml
- filename: artifact-hub-packages-api-openapi.yml
  format: yaml
  label: Artifact Hub Packages API
  slug: artifact-hub-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifact-hub/openapi/artifact-hub-packages-api-openapi.yml
- filename: artifact-hub-repositories-api-openapi.yml
  format: yaml
  label: Artifact Hub Repositories API
  slug: artifact-hub-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifact-hub/openapi/artifact-hub-repositories-api-openapi.yml
- filename: artifact-hub-stats-api-openapi.yml
  format: yaml
  label: Artifact Hub Stats API
  slug: artifact-hub-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifact-hub/openapi/artifact-hub-stats-api-openapi.yml
- filename: artifact-hub-subscriptions-api-openapi.yml
  format: yaml
  label: Artifact Hub Subscriptions API
  slug: artifact-hub-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifact-hub/openapi/artifact-hub-subscriptions-api-openapi.yml
- filename: artifact-hub-users-api-openapi.yml
  format: yaml
  label: Artifact Hub Users API
  slug: artifact-hub-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifact-hub/openapi/artifact-hub-users-api-openapi.yml
- filename: artifact-hub-webhooks-api-openapi.yml
  format: yaml
  label: Artifact Hub Webhooks API
  slug: artifact-hub-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifact-hub/openapi/artifact-hub-webhooks-api-openapi.yml
- filename: artifact-hub-availability-checks-api-openapi.yml
  format: yaml
  label: Artifact Hub Availability checks API
  slug: artifact-hub-availability-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifact-hub/openapi/artifact-hub-availability-checks-api-openapi.yml
- filename: artifact-hub-integrations-api-openapi.yml
  format: yaml
  label: Artifact Hub Integrations API
  slug: artifact-hub-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifact-hub/openapi/artifact-hub-integrations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: artifacthub.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 11 23:59:59 2027 GMT
  host: artifacthub.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Artifact Hub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Artifact Hub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Artifact Hub
provider_slug: artifact-hub
slug: artifact-hub-domain-security
source_filename: artifact-hub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: artifacthub.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: artifacthub.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/artifact-hub/security/artifact-hub-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud-Native
- CNCF
- Helm Charts
- Package Registry
- Discovery
- Open Source
---
