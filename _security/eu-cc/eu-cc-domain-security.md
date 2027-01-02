---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agentcost.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 12:25:01 2027 GMT
  host: agentcost.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AgentCost 2027 — Mistral 5 & Frontier LLM API Pricing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentCost 2027 — Mistral 5 & Frontier LLM API Pricing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AgentCost 2027 — Mistral 5 & Frontier LLM API Pricing
provider_slug: eu-cc
slug: eu-cc-domain-security
source_filename: eu-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentcost.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:25:01 2027 GMT\n  hsts: false\ndomains:\n- domain: agentcost.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eu-cc/security/eu-cc-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
