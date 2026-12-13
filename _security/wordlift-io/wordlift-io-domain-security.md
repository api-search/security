---
api_specs:
- filename: wordlift-io-content-generation-completion-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Completion API
  slug: wordlift-io-content-generation-completion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-completion-api-openapi.yml
- filename: wordlift-io-content-generation-fields-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Fields API
  slug: wordlift-io-content-generation-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-fields-api-openapi.yml
- filename: wordlift-io-content-generation-models-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Models API
  slug: wordlift-io-content-generation-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-models-api-openapi.yml
- filename: wordlift-io-content-generation-presets-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Presets API
  slug: wordlift-io-content-generation-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-presets-api-openapi.yml
- filename: wordlift-io-content-generation-records-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Records API
  slug: wordlift-io-content-generation-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-records-api-openapi.yml
- filename: wordlift-io-content-generation-records-export-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Records Export API
  slug: wordlift-io-content-generation-records-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-records-export-api-openapi.yml
- filename: wordlift-io-content-generation-renders-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Renders API
  slug: wordlift-io-content-generation-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-renders-api-openapi.yml
- filename: wordlift-io-content-generation-stats-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Stats API
  slug: wordlift-io-content-generation-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-stats-api-openapi.yml
- filename: wordlift-io-content-generation-syncs-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Syncs API
  slug: wordlift-io-content-generation-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-syncs-api-openapi.yml
- filename: wordlift-io-content-generation-word-biases-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Word biases API
  slug: wordlift-io-content-generation-word-biases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-word-biases-api-openapi.yml
- filename: wordlift-io-content-generations-api-openapi.yml
  format: yaml
  label: WordLift Content Generations API
  slug: wordlift-io-content-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generations-api-openapi.yml
- filename: wordlift-io-question-and-answer-sets-api-openapi.yml
  format: yaml
  label: WordLift Question and Answer Sets API
  slug: wordlift-io-question-and-answer-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-question-and-answer-sets-api-openapi.yml
- filename: wordlift-io-questions-and-answers-api-openapi.yml
  format: yaml
  label: WordLift Questions and Answers API
  slug: wordlift-io-questions-and-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-questions-and-answers-api-openapi.yml
- filename: wordlift-io-rules-api-openapi.yml
  format: yaml
  label: WordLift Rules API
  slug: wordlift-io-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-rules-api-openapi.yml
- filename: wordlift-io-smartcontents-api-openapi.yml
  format: yaml
  label: WordLift Smart Contents API
  slug: wordlift-io-smartcontents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-smartcontents-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wordlift.io
  spf: true
hosts:
- cert_expires: Jan 20 08:50:49 2027 GMT
  host: wordlift.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WordLift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WordLift, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WordLift
provider_slug: wordlift-io
slug: wordlift-io-domain-security
source_filename: wordlift-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wordlift.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 08:50:49 2027 GMT\n  hsts: false\ndomains:\n- domain: wordlift.io\n  dnssec: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wordlift-io/security/wordlift-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- SEO
- Semantic Web
- Knowledge Graph
- Content Optimization
- Company
---
