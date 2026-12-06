# Product Strategy

**Project:** GeoEnricher

**Team:** ADV

**Version:** 1.0

**Last Updated:** 12/5/2026

## Executive Summary

GeoEnricher is a no-frills web application that enables users to upload and enrich a file containing valid US addresses with data from the Census Geocoder API and ACS (American Community Survey) dataset. The product was born out of a need for SLU's office of enrollment to access geographic/demographic data from students' addresses. 

## Product Vision

### Vision Statement

In 1-2 years, success for GeoEnricher looks like the application being stable and actively used by SLU's office of enrollment. 

### Mission

This product exists to query geographic/demographic data from a provided address(es).

### Success Criteria

- Can reliably and quickly run the pipeline for files with 5000+ rows 

- Reliably allows the client to run the pipeline whenever needed

## User Research and Needs

### Target Users

**Primary:** Data analysts from SLU's office of enrollment

**Secondary:** Other users interested in querying demographic data from addresses

### User Needs and Pain Points

1. **Upload file size:** Users will upload very large files; must optimize for this

## Market and Competitive Analysis

### Market Opportunity

[Why is now the right time for this product? What's changing in the
market/technology/user needs?]

## Product Positioning

### Value Proposition

For analysts needing to obtain geographic/demographic data from large datasets of, GeoEnricher does so reliably and quickly. 

### Key Features and Benefits

1. **ACS Tables:** Able to query data from several American Community Survey tables

2. **File Enrichment:** Retain original file format and append new fields to end

3. **Single address input:** For quickly querying/exploring ACS data

## Product Roadmap

### Current Release

**Theme:** Optimization

**Key Features:**

- Column headers: In Progress

- Responsive styling: In Progress

- Large dataset optimization: Not Started

### Next Release (Sprint [Y])

**Theme:** Large Dataset Optimization

### Future (Beyond Current Iteration)

**Theme:** Exploring other data

**Ideas for exploration:**

- Offer more ACS tables

- Explore other data sources to add as enrichment options

### Architecture Overview
- Docker
- Postgres
- Backend: Express (Typescript)
- Frontend: React (Typescript)

### Technical Constraints

- Large ACS database dump
    - Solved by extracting out only used tables

- External Geocoder API queries bottleneck large datasets

## Go-to-Market and Adoption

### Launch Plan

[How will users discover and start using this product?]

### User Onboarding

Intuitive UX - tech lead can provide demonstrations when needed

## Risks and Mitigation

1. **Large datasets will cause issues**

- Impact: High

- Probability: High

- Mitigation: Our work on this project next semester will address this