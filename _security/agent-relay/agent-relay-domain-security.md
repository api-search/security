---
api_specs:
- filename: agent-relay-openapi-generated.yml
  format: yaml
  label: Agent Relay API
  slug: agent-relay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-relay/openapi/_ae-authored/agent-relay-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: agentrelay.com
  spf: true
hosts:
- cert_expires: Mar  2 12:26:42 2027 GMT
  host: agentrelay.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Agent Relay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent Relay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Agent Relay
provider_slug: agent-relay
slug: agent-relay-domain-security
source_filename: agent-relay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentrelay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:26:42 2027 GMT\n  hsts: false\ndomains:\n- domain: agentrelay.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agent-relay/security/agent-relay-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Collaboration
- Automation
- Open Source
---
