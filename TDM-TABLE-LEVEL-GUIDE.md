# SAP Connector Implementation Guide

## Technical Configuration & Component Reference

This guide walks through deploying partitioned, table-level TDM extraction and in-place masking for SAP source systems, covering all custom components, configuration tables, and task setup required.

## 1. Overview

This document provides a step-by-step implementation guide for deploying the K2View SAP Connector's TDM table-level partitioning support. It covers all custom components, configuration tables, and task setup required to enable partitioned data extraction and masking from SAP source systems.

## 2. Installation

Before proceeding with configuration, ensure the K2View SAP Connector is installed in your environment.

1. Install the K2View SAP Connector package from the K2View marketplace or your internal repository.
2. Verify the connector appears in the project's dependency list after installation.
3. Confirm connectivity to the SAP source system using the connector's built-in test utility.

## 3. Components

### 3.1 Globals

`SAP_PARTITION_SIZE` is the target number of rows per partition (since 3.3.0). Lower it for more, smaller partitions.

| Global Parameter | Default value |
|---|---|
| `SAP_PARTITION_SIZE` | 100,000 |

### 3.2 Flows

The following flows handle partition calculation and data fetching.

#### SapGetPartitionsNumber

Calculates the number of partitions for a table: its row count divided by `SAP_PARTITION_SIZE`, rounded up.

- Input parameters: none besides the ones TDM passes (`columnName`, `MIN` and `MAX` are ignored since 3.3.0 and can be removed)
- Output: Integer representing total partition count
- Used as the `partition_count_source` in `TableLevelDefinitions`

#### SapGetDataByPartition

Fetches the rows of one partition. This flow is called once per partition during the extraction process.

Partitions are cut at primary key values read from the table itself (SAP returns rows in primary key order), so they have (almost) equal row counts, work for any key type (zero-padded, character, composite), and together read every row exactly once. No MIN/MAX setup is needed.

- Input parameters: `selectColumns` (optional)
- Output: Rows from the target SAP table for the given partition
- Used as the `partition_records_flow` in `TableLevelDefinitions`

The same logic is available as the `SapPartitionFilter` actor (inputs: `interface`, `table`, `partitionsNumber`, `currentPartition`; output: the SAP filter for that partition) for custom flows.

**Notes**

- Run on a table that doesn't change during the run: rows inserted or deleted meanwhile can shift a partition boundary.
- Tables without a client field (e.g. DD03L, TADIR) can't be counted by the count API yet, so they can't be partitioned.
- To protect the SAP system, set **Max concurrent SAP calls** on the SAP interface. It limits the SAP calls running at once from one Fabric node, across all partitions and flows.

## 4. MTable Configuration

Two MTables must be configured to enable the partitioned extraction pipeline: `TableLevelDefinitions`, `TableLevelPartitionFlow`.

### 4.1 TableLevelDefinitions

Add one entry per SAP table that will be included in the extraction. Each entry requires the following core fields.

**Core Fields**

Set the following fields for each table entry:

| Field | Value / Description |
|---|---|
| `interface_name` | Name of the SAP interface |
| `schema_name` | Target schema name |
| `table_name` | SAP table name (e.g., `BUT000`) |
| `record_count_flow` | `SAPTableRecordCount` |
| `partition_count_source` | `SapGetPartitionsNumber` |
| `partition_records_flow` | `SapGetDataByPartition` |

### 4.2 TableLevelPartitionFlow

Only one parameter row is needed per table:

| flow_name | param_name | value |
|---|---|---|
| `SapGetDataByPartition` | `selectColumns` | Pipe-separated list of columns required for masking, e.g. `CLIENT\|PARTNER\|NAME_FIRST\|NAME_LAST`. Leave it out to read all columns. |

**Upgrading from 3.2.x:** the `columnName`, `MIN` and `MAX` rows are no longer used and can be deleted. Partitions now follow row counts, so the number of partitions of a table can change: check `SAP_PARTITION_SIZE`.
