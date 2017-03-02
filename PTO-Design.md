The design of the PTO is divided into three layers. Bottom-up:

- schema: all structured data is stored in a PostgreSQL relational database. Raw data is stored as flat files, with metadata in the database.
- api: the primary interface to the PTO is based on a Web API, implemented in the Flask microframework.
- frontend: A web frontend handles query and analysis management, as well as query result visualization.

This design document is a work in progress. It aims to describe the final design goal of the PTO, not the present state of the codebase.

# Schema

## Raw Measurement Metadata

## Observations and Observation Sets

## Analyzers and Analyses

## Queries

are in [IQL](https://github.com/mami-project/pto-postgres/wiki/IQL)

# API

## Raw Measurement Data Management

## Analysis Runtime

## Query Runtime

# Frontends