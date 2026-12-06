# Product Strategy

**Project:** RepoExplorer

**Team:** ADV

**Version:** 1.0

**Last Updated:** 12/5/2026

## Executive Summary

RepoExplorer is an open-source repository browser developed by Open Source with SLU. It is a fork of the original RepoExplorer project developed by the UC OSPO Network.

The project builds a modern web architecture around the original work by providing an interactive web application that makes open-source repository and organization data easier to access, explore, and understand. Users can interact with dashboards, charts, tables, and filters to identify trends and gain insights into open-source software.

In addition, the project includes a Typescript CLI rebuild of the RepoFinder project; this will allow for continuous updates of the project data. 

## Product Vision

### Vision Statement

In 1-2 years our RepoExplorer fork will be stable with OSS-SLU's support, and contributions will be received from other developers/researchers. 

### Mission

This product exists as an optimized rebuild of the original work done by Juanita Gomez in the UC OSPO Network. 

### Success Criteria

- Continued collaboration with UC OSPO

- Contributors from both OSPOs

- External contributors

## User Research and Needs

### Target Users

**Primary:** Researchers interested in analyzing/visualizing open source repository data

### User Needs and Pain Points

1. **Amount of data:** A lot of data is scraped from Github, forcing us to be creative in optimizations

2. **LLM Costs:** The data classifications relied on OpenAI queries; very expensive

3. **Compute:** Implemented local LLM to address cost pain point - compute resources are a trade off pain point

## Market and Competitive Analysis

### Existing Solutions

1. **Original Project**

- Strengths: Good for researches who already know Python

- Weaknesses: Performance

- Our differentiation: More robust client-server model greatly improves performance, repofinder reimplementation enables continuous data refresh

### Value Proposition

Our RepoExplorer fork is for users who value performance over ease-of-development.

### Key Features and Benefits

1. **Dashboard browsing:** User can explore the various charts and graphs in the dashboards

2. **Downloading repo data:** The user can use the "Browse" dashboard to download raw repository data

3. **Scrape and classify data:** RepoFinder CLI users can scrape Github data and interact with the v1/chat LLM API to classify the data

## Product Roadmap

### Current Release

**Theme:** Rebuilding original application

**Key Features:**

- Dashboard functionalities: Complete

- Dashboard styling: Almost Complete

- RepoFinder: In Progress

### Next Release

**Theme:** RepoFinder

**Planned Features:**

- RepoFinder LLM compatibility

- Dashboard data optimizations

### Future (Beyond Current Iteration)

**Theme:** Full launch

## Technical Approach
Utilizing concurrency as much as possible to speed up scraping processes, taking advantage of local open source LLMs. 

### Architecture Overview
- Docker
- Postgres
- Backend: Express (Typescript)
- Frontend: React (Typescript)

### Technical Constraints

- Compute for local LLM

- Keeping current with the original project

### Technical Risks

1. **Not having enough compute for the local LLM:** The chat API we are using is compatible with OpenAI, so we can fallback on that if compute becomes too much of an issue for the local LLM. 

## Go-to-Market and Adoption

### Launch Plan

The original project has an existing community of users - the launch of this fork will be announced to the community. 

### User Onboarding

The product will work nearly identically to the existing project. 

### Success Metrics

- [Metric]: [Target value]

- [Metric]: [Target value]

- [Metric]: [Target value]

## Risks and Mitigation

1. **Users prefer original project**

- Impact: High

- Probability: Low

- Mitigation: Prepare performance comparisons to better convince users to use our fork
