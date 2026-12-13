---
api_specs:
- filename: mailsenpai-log-api-openapi.yml
  format: yaml
  label: SMTP Senpai Log API
  slug: mailsenpai-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsenpai/openapi/mailsenpai-log-api-openapi.yml
- filename: mailsenpai-sending-api-openapi.yml
  format: yaml
  label: SMTP Senpai Sending API
  slug: mailsenpai-sending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsenpai/openapi/mailsenpai-sending-api-openapi.yml
- filename: mailsenpai-suppression-api-openapi.yml
  format: yaml
  label: SMTP Senpai Suppression API
  slug: mailsenpai-suppression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsenpai/openapi/mailsenpai-suppression-api-openapi.yml
- filename: mailsenpai-webhooks-api-openapi.yml
  format: yaml
  label: SMTP Senpai Webhooks API
  slug: mailsenpai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsenpai/openapi/mailsenpai-webhooks-api-openapi.yml
- filename: mailsenpai-website-forms-api-openapi.yml
  format: yaml
  label: SMTP Senpai Website forms API
  slug: mailsenpai-website-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsenpai/openapi/mailsenpai-website-forms-api-openapi.yml
- filename: mailsenpai-account-api-openapi.yml
  format: yaml
  label: MailSenpai Account API
  slug: mailsenpai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsenpai/openapi/mailsenpai-account-api-openapi.yml
- filename: mailsenpai-smtp-senpai-api-api-openapi.yml
  format: yaml
  label: MailSenpai SMTP Senpai API
  slug: mailsenpai-smtp-senpai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailsenpai/openapi/mailsenpai-smtp-senpai-api-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: mailsenpai.com
  spf: true
hosts:
- cert_expires: Jan 26 19:45:29 2027 GMT
  host: en.mailsenpai.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 19 07:13:14 2027 GMT
  host: app.mailsenpai.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MailSenpai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MailSenpai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MailSenpai
provider_slug: mailsenpai
slug: mailsenpai-domain-security
source_filename: mailsenpai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: en.mailsenpai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 19:45:29 2027 GMT\n  hsts: false\n- host: app.mailsenpai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:13:14 2027 GMT\n  hsts: false\ndomains:\n- domain: mailsenpai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailsenpai/security/mailsenpai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email Marketing
- SMTP relay
- Artificial Intelligence
- Newsletter platform
- Transactional Email
---
