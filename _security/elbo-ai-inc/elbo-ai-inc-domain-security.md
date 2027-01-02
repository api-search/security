---
api_specs:
- filename: elbo-ai-inc-audio-uploads-api-openapi.yml
  format: yaml
  label: ELBO AI, INC Audio Uploads API
  slug: elbo-ai-inc-audio-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbo-ai-inc/openapi/elbo-ai-inc-audio-uploads-api-openapi.yml
- filename: elbo-ai-inc-text-to-speech-api-openapi.yml
  format: yaml
  label: ELBO AI, INC Text to Speech API
  slug: elbo-ai-inc-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbo-ai-inc/openapi/elbo-ai-inc-text-to-speech-api-openapi.yml
- filename: elbo-ai-inc-usage-api-openapi.yml
  format: yaml
  label: ELBO AI, INC Usage API
  slug: elbo-ai-inc-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbo-ai-inc/openapi/elbo-ai-inc-usage-api-openapi.yml
- filename: elbo-ai-inc-videos-api-openapi.yml
  format: yaml
  label: ELBO AI, INC Videos API
  slug: elbo-ai-inc-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbo-ai-inc/openapi/elbo-ai-inc-videos-api-openapi.yml
- filename: elbo-ai-inc-voices-api-openapi.yml
  format: yaml
  label: ELBO AI, INC Voices API
  slug: elbo-ai-inc-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbo-ai-inc/openapi/elbo-ai-inc-voices-api-openapi.yml
- filename: elbo-ai-inc-puppets-api-openapi.yml
  format: yaml
  label: Puppetry Puppets API
  slug: elbo-ai-inc-puppets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbo-ai-inc/openapi/elbo-ai-inc-puppets-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: puppetry.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - facebook
  - google
  - openai
  - stripe
hosts:
- cert_expires: Mar 12 00:42:30 2027 GMT
  host: puppetry.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 01:05:28 2027 GMT
  host: www.puppetry.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Puppetry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Puppetry, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Puppetry
provider_slug: elbo-ai-inc
slug: elbo-ai-inc-domain-security
source_filename: elbo-ai-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: puppetry.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 00:42:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.puppetry.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 01:05:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: puppetry.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - facebook\n  - google\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elbo-ai-inc/security/elbo-ai-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Video
- Text-to-Speech
- Voice
- Generative AI
- Avatars
- Content Creation
- Developer API
- MCP
---
