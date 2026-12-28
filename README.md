# Awesome-Medical-MCP-Servers [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
A collection of Medical MCP servers.

- [Awesome-Medical-MCP-Servers ](#awesome-medical-mcp-servers-)
  - [What is MCP?](#what-is-mcp)
  - [Tutorials](#tutorials)
  - [Servers](#servers)
  - [Acknowledgements](#acknowledgements)

## What is MCP?

[MCP](https://modelcontextprotocol.io/) is an open protocol that enables AI models to securely interact with local and remote resources through standardized server implementations. This list focuses on production-ready and experimental MCP servers that extend AI capabilities through file access, database connections, API integrations, and other contextual services.

## Tutorials

* [Model Context Protocol (MCP) Quickstart](https://glama.ai/blog/2024-11-25-model-context-protocol-quickstart)
* [Setup Claude Desktop App to Use a SQLite Database](https://youtu.be/wxCCzo9dGj0)

## Servers

- [379173546hotmail-hub/stackbiomed-mcp-biobench](https://github.com/379173546hotmail-hub/stackbiomed-mcp-biobench) - Local read-only MCP server for looking up supplement labels, NIH nutrient upper-limit references, and cited drug–nutrient literature; includes a benchmark dataset.
- [acashmoney/bio-mcp](https://github.com/acashmoney/bio-mcp) - A Model Context Protocol (MCP) server designed to enhance large language models with protein structure analysis capabilities.
- [andybrandt/mcp-simple-pubmed](https://github.com/andybrandt/mcp-simple-pubmed) - An MCP server that provides access to PubMed articles through the Entrez API.
- [chia-health/chia-mcp](https://github.com/chia-health/chia-mcp) - The first MCP server that lets AI agents handle the entire prescription journey for their users. From finding the right medication to completing intake, signing consents, paying via Stripe ACP, and tracking delivery. Every intake is reviewed and approved by a US-licensed provider, medications delivered from FDA-regulated pharmacies. 30 tools, GLP-1 weight loss (semaglutide, tirzepatide) and longevity treatments. HIPAA-compliant, all 50 states. Remote streamable HTTP server at https://mcp.chia.health/.
- [chris-lovejoy/medical-mcp](https://github.com/chris-lovejoy/medical-mcp) - A connector to allow Claude Desktop (or any MCP client) to access medical guidance from the National Institute for Health and Care Excellence (NICE).
- [ChristianHinge/dicom-mcp](https://github.com/ChristianHinge/dicom-mcp) - A Model Context Protocol server for DICOM (Digital Imaging and Communications in Medicine) interactions.
- [erinheit451/supplement-advisor-mcp](https://github.com/erinheit451/supplement-advisor-mcp) - An MCP server for evidence-based dietary supplement guidance: cost-per-effective-dose recommendations, form/bioavailability comparisons, medication-nutrient interaction checks, and clinical dosing with PubMed citations.
- [firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server) - MCP server with PubMed, bioRxiv, medRxiv and arXiv literature search and full-text passages where available. Includes Firecrawl Search, Scrape, Parse, Crawl, Map, Interact and Monitor, plus [Firecrawl Alexandria](https://alexandria.firecrawl.dev/tools/disease-burden-versus-research-attention-gap?utm_source=awesome-medical-mcp-servers&utm_medium=integration) healthcare data workflows. Hosted at `https://mcp.firecrawl.dev/v2/mcp`; keyless access is rate-limited to Search, Scrape and Parse. Firecrawl Alexandria requires a connected account with Firecrawl Alexandria access.
- [fluxinc/dicom-mcp-server](https://github.com/fluxinc/dicom-mcp-server) - A Model Context Protocol (MCP) server for DICOM connectivity testing.
- [grll/pubmedmcp](https://github.com/grll/pubmedmcp) - A MCP server that allows to search and fetch articles from PubMed.
- [iddogino/HealthMCP](https://github.com/iddogino/HealthMCP) - MCP integration for syncing Apple Health data from an iPhone to a paired client. The project documents client-side encryption and OAuth pairing.
- [jackkuo666/medrxiv-mcp-server](https://github.com/jackkuo666/medrxiv-mcp-server) - A bridge between AI assistants and medRxiv's preprint repository through the Model Context Protocol (MCP).
- [johnyquest7/Medical_calculator_MCP](https://github.com/johnyquest7/Medical_calculator_MCP) - An MCP server for medical calculations.
- [Kartha-AI/agentcare-mcp](https://github.com/Kartha-AI/agentcare-mcp) - A Model Context Protocol (MCP) server that provides healthcare tools and prompts for interacting with FHIR data and medical resources on EMRs like Cerner and Epic using Claude Desktop and Goose Desktop.
- [MoleCare/molecare-mcp](https://github.com/MoleCare/molecare-mcp) - Educational dermatology reference for lesion terminology, ABCDE criteria, and terminology mapping. Local mock mode is available; not for diagnosis.
- [OMOPHub/omophub-mcp](https://github.com/OMOPHub/omophub-mcp) - MCP server for searching and mapping OMOP standardized vocabularies, including SNOMED CT, ICD-10, LOINC, and RxNorm.
- [OpiCalc MCP](https://github.com/jjingofarouk/opicalc-mcp) - Local stdio server for structured clinical drug search, medication interaction screening, supported clinical calculations and guideline search via the authenticated OpiCalc API.
- [PantelisGeorgiadis/dicomweb-mcp-server](https://github.com/PantelisGeorgiadis/dicomweb-mcp-server) - A DICOMweb Model Context Protocol (MCP) server implementation.
- [peter-fusek/oncofiles](https://github.com/peter-fusek/oncofiles) - AI-powered medical document management for cancer patients. Connects Google Drive, Gmail, and Calendar to any MCP client.
- [rikachu225/mcp-pubmed-server](https://github.com/rikachu225/mcp-pubmed-server) - An MCP server implementation for accessing PubMed data with focus on open access content.
- [ryoureddy/medadapt-content-server](https://github.com/ryoureddy/medadapt-content-server) - A specialized Model Context Protocol (MCP) server for Claude Desktop that enhances AI-assisted medical learning by fetching and processing educational resources from PubMed, NCBI Bookshelf, and user-provided documents.
- [tylergibbs1/backwork-mcp](https://github.com/tylergibbs1/backwork-mcp) - MCP connector for Backwork healthcare payer policy and coding reference, including prior authorization and claim checks. Requires an API key locally or OAuth for the hosted service.
- [Verateca/Verateca-mcp](https://github.com/Verateca/Verateca-mcp) - Hosted read-only MCP server for dietary supplement label lookup, ingredient totals, and country-specific published upper limits.
- [zhaoyouj/mcp-slicer](https://github.com/zhaoyouj/mcp-slicer) - MCP-Slicer connects 3D Slicer with model clients like Claude Desktop or Cline through the Model Context Protocol (MCP), enabling direct interaction and control of 3D Slicer. This integration allows for medical image processing, scene creation, and manipulation using natural language.

## Acknowledgements

- [@punkpeye](https://github.com/punkpeye) for creating the original [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) repository.

