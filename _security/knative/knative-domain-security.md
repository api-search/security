---
api_specs:
- filename: knative-brokers-api-openapi.yml
  format: yaml
  label: Knative Brokers API
  slug: knative-brokers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knative/openapi/knative-brokers-api-openapi.yml
- filename: knative-channels-api-openapi.yml
  format: yaml
  label: Knative Channels API
  slug: knative-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knative/openapi/knative-channels-api-openapi.yml
- filename: knative-configurations-api-openapi.yml
  format: yaml
  label: Knative Configurations API
  slug: knative-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knative/openapi/knative-configurations-api-openapi.yml
- filename: knative-domainmappings-api-openapi.yml
  format: yaml
  label: Knative DomainMappings API
  slug: knative-domainmappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knative/openapi/knative-domainmappings-api-openapi.yml
- filename: knative-revisions-api-openapi.yml
  format: yaml
  label: Knative Revisions API
  slug: knative-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knative/openapi/knative-revisions-api-openapi.yml
- filename: knative-routes-api-openapi.yml
  format: yaml
  label: Knative Routes API
  slug: knative-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knative/openapi/knative-routes-api-openapi.yml
- filename: knative-subscriptions-api-openapi.yml
  format: yaml
  label: Knative Subscriptions API
  slug: knative-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knative/openapi/knative-subscriptions-api-openapi.yml
- filename: knative-triggers-api-openapi.yml
  format: yaml
  label: Knative Triggers API
  slug: knative-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knative/openapi/knative-triggers-api-openapi.yml
- filename: knative-apis-api-openapi.yml
  format: yaml
  label: Knative APIS API
  slug: knative-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knative/openapi/knative-apis-api-openapi.yml
- filename: knative-event-sources-api-openapi.yml
  format: yaml
  label: Knative Event Sources API
  slug: knative-event-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knative/openapi/knative-event-sources-api-openapi.yml
- filename: knative-event-types-api-openapi.yml
  format: yaml
  label: Knative Event Types API
  slug: knative-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knative/openapi/knative-event-types-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: knative.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: default.svc
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  2 19:23:51 2027 GMT
  host: knative.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: kubernetes.default.svc
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Knative Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Knative, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Knative
provider_slug: knative
slug: knative-domain-security
source_filename: knative-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: knative.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 19:23:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: kubernetes.default.svc\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: knative.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: default.svc\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/knative/security/knative-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Auto-Scaling
- Cloud-Native
- Event-Driven
- Graduated
- Kubernetes
- Serverless
---
