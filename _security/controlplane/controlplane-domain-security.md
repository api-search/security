---
api_specs:
- filename: controlplane-about-api-openapi.yml
  format: yaml
  label: ControlPlane About API
  slug: controlplane-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-about-api-openapi.yml
- filename: controlplane-artifacts-api-openapi.yml
  format: yaml
  label: ControlPlane Artifacts API
  slug: controlplane-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-artifacts-api-openapi.yml
- filename: controlplane-audit-api-openapi.yml
  format: yaml
  label: ControlPlane Audit API
  slug: controlplane-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-audit-api-openapi.yml
- filename: controlplane-controlplane-api-api-openapi.yml
  format: yaml
  label: ControlPlane ControlPlane API
  slug: controlplane-controlplane-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-controlplane-api-api-openapi.yml
- filename: controlplane-docker-api-openapi.yml
  format: yaml
  label: ControlPlane Docker API
  slug: controlplane-docker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-docker-api-openapi.yml
- filename: controlplane-health-api-openapi.yml
  format: yaml
  label: ControlPlane Health API
  slug: controlplane-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-health-api-openapi.yml
- filename: controlplane-helm-api-openapi.yml
  format: yaml
  label: ControlPlane Helm API
  slug: controlplane-helm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-helm-api-openapi.yml
- filename: controlplane-org-api-openapi.yml
  format: yaml
  label: ControlPlane Org API
  slug: controlplane-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-org-api-openapi.yml
- filename: controlplane-quota-catalog-api-openapi.yml
  format: yaml
  label: ControlPlane Quota Catalog API
  slug: controlplane-quota-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-quota-catalog-api-openapi.yml
- filename: controlplane-quota-increase-requests-api-openapi.yml
  format: yaml
  label: ControlPlane Quota Increase Requests API
  slug: controlplane-quota-increase-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-quota-increase-requests-api-openapi.yml
- filename: controlplane-resources-api-openapi.yml
  format: yaml
  label: ControlPlane Resources API
  slug: controlplane-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-resources-api-openapi.yml
- filename: controlplane-signups-api-openapi.yml
  format: yaml
  label: ControlPlane Signups API
  slug: controlplane-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/controlplane/openapi/controlplane-signups-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: controlplane.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - anthropic
  - google
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cpln.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 16 01:16:32 2027 GMT
  host: controlplane.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 02:54:32 2027 GMT
  host: docs.controlplane.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 15:03:39 2027 GMT
  host: api.cpln.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ControlPlane Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ControlPlane, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ControlPlane
provider_slug: controlplane
slug: controlplane-domain-security
source_filename: controlplane-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: controlplane.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 01:16:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.controlplane.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 02:54:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.cpln.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:03:39 2027 GMT\n  hsts: null\ndomains:\n- domain: controlplane.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n \
  \ dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cpln.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/controlplane/security/controlplane-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cloud
- Virtualization
- Artificial Intelligence
- DevOps
---
