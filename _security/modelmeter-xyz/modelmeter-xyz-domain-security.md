---
api_specs:
- filename: modelmeter-xyz-check-api-openapi.yml
  format: yaml
  label: Modelmeter Check API
  slug: modelmeter-xyz-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-check-api-openapi.yml
- filename: modelmeter-xyz-deprecations-api-openapi.yml
  format: yaml
  label: Modelmeter Deprecations API
  slug: modelmeter-xyz-deprecations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-deprecations-api-openapi.yml
- filename: modelmeter-xyz-estimate-api-openapi.yml
  format: yaml
  label: Modelmeter Estimate API
  slug: modelmeter-xyz-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-estimate-api-openapi.yml
- filename: modelmeter-xyz-events-api-openapi.yml
  format: yaml
  label: Modelmeter Events API
  slug: modelmeter-xyz-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-events-api-openapi.yml
- filename: modelmeter-xyz-events-json-api-openapi.yml
  format: yaml
  label: Modelmeter Events.json API
  slug: modelmeter-xyz-events-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-events-json-api-openapi.yml
- filename: modelmeter-xyz-feed-json-api-openapi.yml
  format: yaml
  label: Modelmeter Feed.json API
  slug: modelmeter-xyz-feed-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-feed-json-api-openapi.yml
- filename: modelmeter-xyz-model-api-openapi.yml
  format: yaml
  label: Modelmeter Model API
  slug: modelmeter-xyz-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-model-api-openapi.yml
- filename: modelmeter-xyz-models-api-openapi.yml
  format: yaml
  label: Modelmeter Models API
  slug: modelmeter-xyz-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-models-api-openapi.yml
- filename: modelmeter-xyz-pricing-json-api-openapi.yml
  format: yaml
  label: Modelmeter Pricing.json API
  slug: modelmeter-xyz-pricing-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modelmeter-xyz/openapi/modelmeter-xyz-pricing-json-api-openapi.yml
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
  domain: modelmeter.xyz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 19 23:32:34 2027 GMT
  host: modelmeter.xyz
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Modelmeter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Modelmeter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Modelmeter
provider_slug: modelmeter-xyz
slug: modelmeter-xyz-domain-security
source_filename: modelmeter-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: modelmeter.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 23:32:34 2027 GMT\n  hsts: false\ndomains:\n- domain: modelmeter.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modelmeter-xyz/security/modelmeter-xyz-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Changelog
- Pricing
- Datasets
- OpenAPI
- Modelmeter
---
