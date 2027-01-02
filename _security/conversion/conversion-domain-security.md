---
api_specs:
- filename: conversion-audiences-api-openapi.yml
  format: yaml
  label: Conversion Audiences API
  slug: conversion-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversion/openapi/conversion-audiences-api-openapi.yml
- filename: conversion-campaigns-api-openapi.yml
  format: yaml
  label: Conversion Campaigns API
  slug: conversion-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversion/openapi/conversion-campaigns-api-openapi.yml
- filename: conversion-contacts-api-openapi.yml
  format: yaml
  label: Conversion Contacts API
  slug: conversion-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversion/openapi/conversion-contacts-api-openapi.yml
- filename: conversion-custom-objects-api-openapi.yml
  format: yaml
  label: Conversion Custom Objects API
  slug: conversion-custom-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversion/openapi/conversion-custom-objects-api-openapi.yml
- filename: conversion-events-api-openapi.yml
  format: yaml
  label: Conversion Events API
  slug: conversion-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversion/openapi/conversion-events-api-openapi.yml
- filename: conversion-exports-api-openapi.yml
  format: yaml
  label: Conversion Exports API
  slug: conversion-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversion/openapi/conversion-exports-api-openapi.yml
- filename: conversion-fields-api-openapi.yml
  format: yaml
  label: Conversion Fields API
  slug: conversion-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversion/openapi/conversion-fields-api-openapi.yml
- filename: conversion-forms-api-openapi.yml
  format: yaml
  label: Conversion Forms API
  slug: conversion-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversion/openapi/conversion-forms-api-openapi.yml
- filename: conversion-full-delete-api-openapi.yml
  format: yaml
  label: Conversion Full Delete API
  slug: conversion-full-delete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversion/openapi/conversion-full-delete-api-openapi.yml
- filename: conversion-workflows-api-openapi.yml
  format: yaml
  label: Conversion Workflows API
  slug: conversion-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversion/openapi/conversion-workflows-api-openapi.yml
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
  domain: conversion.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
  - stripe
  - zoom
hosts:
- cert_expires: Feb 12 07:53:49 2027 GMT
  host: conversion.ai
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Mar 17 04:18:12 2027 GMT
  host: docs.conversion.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 18:01:38 2027 GMT
  host: pub-api.conversion.ai
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Conversion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Conversion, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Conversion
provider_slug: conversion
slug: conversion-domain-security
source_filename: conversion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: conversion.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 07:53:49 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.conversion.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 04:18:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: pub-api.conversion.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:01:38 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: conversion.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n\
  \  - microsoft\n  - openai\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/conversion/security/conversion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketing
- Automation
- Artificial Intelligence
- B2B
- Software-as-a-Service
- Platform
---
