# SAP Connector

[Introduction](#description)
- [Compatibility Matrix](#compatibility-matrix)
- [SAP Broadway Actors](#sap-broadway-actors)
- [SAP LU Tables](#sap-lu-tables)
- [TDM Table-Level Partitioned Extraction](#tdm-table-level-partitioned-extraction)

[Installation](#installation)
- [Step 1: Install the SAP Connector](#step-1-install-the-sap-connector)
- [Step 2: Install SAP TR Files on Your SAP System](#step-2-install-sap-tr-files-on-your-sap-system)
- [Step 3: Validate SAP System installation](#step-3-validate-sap-system-installation)
- [Step 4: Control access to SAP tables](#step-4-control-access-to-sap-tables)
- [Step 5: Create and validate SAP DB Interface](#step-5-create-and-validate-sap-db-interface)
    - [Create SAP Interface](#create-an-sap-interface)
    - [Mandatory Parameters for Interface Creation](#mandatory-parameters-for-interface-creation)
    - [Validate the Interface](#validate-the-interface)

[How To Use](#how-to-use)
 - [Step 1: Create Catalog for your SAP tables](#step-1-create-catalog-for-your-sap-tables)
- [Step 2: Run the Catalog’s discovery process](#step-2-run-the-catalogs-discovery-process)
- [Step 3: Add SAP tables to your LU Schema](#step-3-add-sap-tables-to-your-lu-schema)

[Performance considerations](#performance-considerations)
- [Interface Parameters](#interface-parameters)
- [Prefetching in extract actors](#prefetching-in-extract-actors)
- [BW Actor Parameters](#broadway-actor-parameters)

[Changelog](#changelog)

# 

# Introduction

The SAP Connector library is designed to enable seamless integration between K2view and SAP systems.

The connector uses APIs specifically built for the K2view connector, which must be installed on the SAP system.

## Compatibility Matrix

| Fabric version | SAP Connector version | TDM support                            |
|----------------|-----------------------|----------------------------------------|
| 8.1            | v1                    | Requires `SAP for TDM` extension |
| 8.2+            | v2                    | Requires `SAP for TDM` extension |
| 8.2+           | v3                    | Built-in support, starting from TDM 9.4 |

> Notes:
> - If you're not using TDM, pick any connector version compatible with your Fabric version.  
> - If you're using a TDM version older than 9.4, you will need to install `SAP for TDM` according to its compatibility matrix.  
> - If you're using TDM 9.4 or higher, use v3 of the connector without `SAP for TDM`.

## SAP Broadway Actors

The library includes the below built-in Actors:

-   **SapTableExtract** - Extracts data from an SAP table.
    -   **Filter Input**: Acts like a WHERE clause in SQL, allowing you to filter the table's records.
    -   **Limit Input**: Restricts the number of extracted records.
-   **SapTableLoad** - Loads data into an SAP table.
    -   **Operation Input**: Determines the operation to perform on the SAP system:
        -   INSERT: Inserts records into the table. If a record with the same primary key already exists, it will be overwritten (equivalent to a delete followed by an insert): columns that are not sent are emptied.
        -   UPSERT: Inserts a new record if it does not exist. If the record already exists, only the columns sent are updated; the others keep their values. Use it when you load only some of the columns, e.g. for in-place masking.
    -   **Transaction mode:**
        -   SYNC: API calls are executed sequentially.
        -   ASYNC: API calls are executed asynchronously.
-   **SapDelete** - Deletes data from an SAP table based on specified keys.
-   **SapTruncate** - Clears all data from an SAP table.
-   **SapTableQuery** - Used in LU Table population to extract data from a table based on the linking field values in the parent table.
-   **SapSequence** - Fetches the next (or initial) sequence given a number range interval and object.
-   **SapTableCount** - Counts the records of an SAP table.

## SAP LU Tables

To add tables to the LU Schema, use the **DB Explorer**. After running the **Catalog** on the SAP interface, the DB Explorer will display the available tables.

## TDM Table-Level Partitioned Extraction

Starting from v3.2.0, TDM table-level extraction supports splitting large SAP tables into parallel partitions, as well as in-place masking updates, via a dedicated set of flows (`SapGetPartitionsNumber`, `SapGetDataByPartition`, `SapInPlaceTableLevel`) and MTable configuration. See the [TDM Table-Level Implementation Guide](TDM-TABLE-LEVEL-GUIDE.md) for the full setup walkthrough.

# Installation

## Step 1: Install the SAP Connector

1.  Open your Studio and navigate to the **Extensions** section.
2.  Locate the **SAP Connector** extension in the list.
3.  Click **Install** to add it to your project.  
    ![](media/e1d4a17bd0258cd5814b6065afb3f407.png)

## Step 2: Install SAP TR Files on Your SAP System

1. In the Studio, navigate to **Project → Project Resources → SAP → TRs**.  
2. Download the appropriate TR files for your SAP system and namespace:  
   - **ECC-Z**  
   - **ECC-ZY**  
   - **S4HANA-Z**
3. Install the files in your SAP system.  
> **Note:** The files are organized in folders by version number.  
> You only need to download and install the files from one version (use the latest, which has the highest number).  

## Step 3: Validate SAP System Installation

Refer to the instructions [here](POST-TR-INSTALLATION.md) to ensure a proper installation of the SAP TR files.

## Step 4: Control access to SAP tables
You may specify to which tables you want to provide access via the APIs; this can be done by the config table `ZK2V_TC_RS_TABS`.
- If the table has one entry of a '*' (asterisk), it will allow all tables.
- If the table has a list of tables, it will only allow that list.
- If the table is empty, it will not allow any tables.
> For testing purposes, you can specify '*' as below.

<img width="400" height="593" alt="image-20250811-122700" src="https://github.com/user-attachments/assets/c21174ec-28f7-4ada-b86b-6a7e81752a2f" />


## Step 5: Create and Validate SAP DB Interface

### Create an SAP Interface

1.  In the **Studio**, navigate to **Project → Implementation → Shared Objects → Interfaces**.
2.  Right-click on **Interfaces** and select **New Interface** -  
    ![](media/fd8faeb907b0074f136df8c6fd18d8bf.png)
3.  Choose **SAP** as the Interface Type -  
    ![](media/4a907694a67dcd56ca731b472a2b7012.png)
4.  Name the new interface -  
    ![](media/984aab221fbcead533db80633f190054.png)
5.  Enter the connection details for the SAP system (refer to the below *Mandatory Parameters for Interface Creation* section).
6.  Save the interface configuration.

### 

### Mandatory Parameters for Interface Creation

#### **Connection Parameters:**

-   **Protocol Type**: HTTP/HTTPS
-   **Host**: SAP system host
-   **Port**: SAP system port
-   **User**: Username for connecting to the SAP system
-   **Password**: Password for the SAP system
-   **SAP Namespace**: SAP namespace
-   **SAP Client**: Sap client id - default is 800.

#### **Security Parameters:**

1.  **Disable SSL Certificate Check**:
    1.  Disables certificate validation for HTTPS connections.
    2.  Checking this parameter allows establishing a connection to a secure server using either a self-signed certificate or a certificate from an untrusted authority.
    3.  **Important**: While this ensures the connection is encrypted, it exposes the system to potential man-in-the-middle attacks. It is strongly recommended to address this issue by installing a certificate, which is both trusted and valid, on the server.
2.  **CSRF Enabled**:
    1.  Set this to **true** if CSRF validation is enabled in the SAP system. When enabled, all API calls to SAP will utilize a CSRF token provided by SAP.  
        **Behavior When Enabled:**
        1.  At the start of each SAP session, an additional API call is made to fetch the CSRF token.
        2.  If the token expires and a **403 CSRF validation error** occurs:
            1.  The token is automatically renewed.
            2.  The error is suppressed, ensuring uninterrupted API communication.

#### **Optional Parameters for Debugging and Data Handling:**

1.  **Debug Logging**:
    1.  When set to **true**, it logs each SAP API call at the INFO level: host, API path, SAP processing time and response size. Payloads and responses are not logged, as they can contain personal data.
    2.  For more detailed debugging:
        1.  Leave this flag off.
        2.  Configure logback.xml to show DEBUG-level logs from com.k2view.cdbms.usercode.common.sap for more granular information.
2.  **Use String for Date/Time**:
    1.  SAP Date and Time values can be retrieved as either one of these two options:
        1.  Strings in the format "YYYYmmdd" (Date) and "HHmmss" (Time).
        2.  Parsed java.sql.Date and java.sql.Time objects.
    2.  Setting this flag to **true** retains the values as strings.
    3.  **Recommendation**: Enable this flag unless specific database formatting or Date/Time parsing is explicitly required. Enabling this flag would prevent inconsistencies across systems.

#### **Optimization Parameters (Extract/Load):**

-   **Extract Page Size**: Specifies the number of records to fetch in each Extract API call.
-   **Load Batch Size**: Defines the number of records to upload in each Load API call.
-   **Max concurrent SAP calls (all flows, per node)**: Caps the SAP calls running at once from one Fabric node to this SAP host. Default 8 (since v3.4.0); empty or 0 = unlimited. See [Limiting the Load on SAP](#limiting-the-load-on-sap-max-concurrent-sap-calls).

### Validate the Interface

In the interface, click **Test Connection** to ensure the connection is functioning as expected.

Testing the connection verifies the connectivity between Fabric and the SAP system, ensuring successful integration.

# How To Use

## Step 1: Create Catalog for your SAP Tables

1.  Navigate to: **Project → Implementation → Shared Objects → Interfaces → Discovery** in Studio.
2.  Open the plugins.discovery file.
    1.  In the data_platforms section, add an entry for the SAP interface, specifying the SAP tables to include in the Data Discovery.
3.  Save the file by pressing **Ctrl + S**.

**Important Notes:**

1.  SAP systems contain many tables. It is mandatory to specify the required tables in the data_platform section in order to avoid processing all tables. This section should not be left empty.
2.  The **Category** property of SAP tables serves as the tables’ schema.
3.  The tables listed in the data_platform must include the schema name (Category). If the Category is unknown, use "\*" as a wildcard to represent the schema.

    ![](media/1b7f74870716df07560d841f565e8c06.png)

## Step 2: Run the Catalog’s discovery process

#### 

1.  Navigate to **Project → Implementation → Shared Objects → Interfaces → Other** in your studio.
2.  Right-click the SAP interface you intend to run the Catalog on and select 'Run Discovery Job' -

    ![](media/23e49f03da8f0f2dca14ee24c900bbe6.png)

3.  Validate that the Discovery Job has finished, and a new Catalog was created. Expect to see the below pop-up window:

    ![](media/650fecb76daea03cbdb44b0e0f66ead2.png)

4.  Open the Catalog to see the created relations -![](media/8676d7f88759b4f4836cd94262ed1138.png)
5.  Build the artifacts for the newly generated Catalog -

    ![](media/1a803e8f748d68d76bdb996a3502a757.png)

## Step 3: Add SAP Tables to your LU Schema

#### Create a New LU Schema

1.  Navigate to: **Project → Implementation**.
    1.  Right-click on **Logical Units/Data Product** and select ‘**New Data Product (Logical Unit)...’**.
    2.  Name the new Logical Unit (LU) and select the default type.

#### Add SAP Tables to the LU Schema

1.  Open the schema of the newly created LU.
2.  Go to the **INTERFACE EXPLORER** tab.
3.  Open the **SAP Interface** and locate the root table.
4.  Right-click on the root table and select **Add Table to Schema with Descendants**.

    ![](media/031fdf1785a5761aa0893195fe55ca36.png)

    This action will include the root table along with its related tables in the schema.  
    ![](media/78e729b4fa23d475eebb28c6523dc0a4.png)

# Performance considerations

## Interface Parameters

The **Extract/Load** section of the interface includes two key parameters that impact performance:

1.  **Extract Page Size**:
    1.  Specifies the number of records to request in each API extract call.
2.  **Load Batch Size**:
    1.  Defines the number of records to load in each API load call. Note that this value may be overridden by the SapTableLoad actor.

These parameters have default values, but they can be adjusted. It is recommended to adjust the values per the table’s number of records and fields, as it would lead to a better performance. For example, when loading data in an ASYNC mode, the **Extract Page Size** parameter’s value should be higher than the **Load Batch Size** parameter’s value.

### Limiting the Load on SAP: Max Concurrent SAP Calls

Every SAP call made by the connector occupies one SAP **dialog work process**, the same pool that interactive SAP users rely on. A database interface is naturally capped by its JDBC connection pool; the SAP interface calls SAP over HTTP and has no such pool. Without a limit, the number of parallel calls grows with the number of workers and with each Load actor's threads.

The interface parameter **Max concurrent SAP calls** (`maxConcurrentSapCalls`) caps the SAP calls running at once: reads, loads, deletes and counts of all flows together. Calls above the limit wait for a free slot; they do not fail. A call that SAP itself rejects under load is not retried. It defaults to **8** (since v3.4.0), also for interfaces saved before the setting existed, which show 8 in Studio; set it to empty or 0 for no limit.

How it relates to other settings:

-   **Workers** (the task's maximum number of workers) decide how many units of work run in parallel. In a TDM table-level task, a unit of work is one table, or one table partition when partitioning is used: a worker reads that partition (`SapGetDataByPartition`), masks it, and writes it back (`SapInPlaceTableLevel` → `SapTableLoad`). In an entity-based task or a Fabric batch, it is one instance. `maxConcurrentSapCalls` decides how many of the running workers can be inside a SAP call at the same moment. The two do not conflict: the interface limit applies on top of the workers.
-   **SapTableLoad `maxConcurrentApiCalls`** (ASYNC mode) is the most parallel write calls *one* worker's load may use, for one table. When empty, it takes the interface limit, or 20 when the interface has none; it is always capped by the interface limit. Loads running at the same time share the interface limit's slots: a load waits for a free slot before it sends its next batch, so it stops reading and masking while SAP is busy instead of queuing batches in memory.
-   **Without an interface limit, loads multiply:** 8 workers, each writing back a partition with `maxConcurrentApiCalls` = 10, can run up to 80 SAP update calls at once, plus their reads.

Things to know:

-   **The limit is per Fabric node.** With 3 Fabric nodes and a limit of 8, SAP can receive up to 24 calls at once. Divide the SAP budget by the number of nodes.
-   **Interfaces to the same SAP host share one limit**, whatever their client (since v3.4.1; before, each client had its own). When they set different values, the lowest one applies to all of them. Use the same host value in all interfaces to one SAP system: each different host name or IP address gets its own limit.
-   **Raising the limit takes effect after a Fabric restart.** Lowering it applies to the next flows that open the interface, without a restart.

Recommendations:

1.  Size **Max concurrent SAP calls** from the SAP system. Our rule of thumb is at most about half of the dialog work processes on the application servers that receive the calls (profile parameter `rdisp/wp_no_dia`, set per application server; see SM50), divided by the number of Fabric nodes. The default of 8 is a starting point: tune it with the SAP Basis team.
2.  Use the workers as the main lever: they decide how many partitions progress in parallel. Keep them about equal to the limit, or a little above it, since a worker also spends time masking between SAP calls. More workers only wait for a slot, which shows as slower SAP actors rather than higher throughput.
3.  Leave **SapTableLoad `maxConcurrentApiCalls`** empty. Set it only to keep one large load from taking all the slots.

**In v3.3.0**, a load's threads waited for a slot only after taking their batch, so with many loads at once (e.g. 8 workers on partitions) each load held up to `maxConcurrentApiCalls` batches in memory on waiting threads. On v3.3.0, set `maxConcurrentApiCalls` to about the interface limit divided by the number of workers, with a minimum of 1 or 2.

### Prefetching in Extract Actors

As SAP data is retrieved in pages, a mechanism was added to prefetch the subsequent page as soon as the current one is requested, ensuring it is ready for use with no delay.

## Broadway Actor Parameters

The **SapTableLoad** actor includes performance-enhancing parameters:

1.  **Batch & Batch Size**:
    1.  Set the **Batch** to **true** to enable loading the **Batch Size**’s number of records in each load API call.
    2.  Following the above setting, adjust the **Batch Size** for a better performance (the default value is set in the interface’s **Load Batch Size** parameter).
    3.  Note: If the **Batch** is set to **true**, the stage(s) in the Broadway flow must operate in a **Transaction Mode**.
    4.  Additional improvement option:

        To aggregate the batch records using multiple threads:

2.  Create a new Broadway flow and add the **SapTableLoad** Actor -

    ![](media/c6d63a242b2c6e3161a994a8bca5ba2f.png)

3.  In the original Load flow, call the flow created in step 1 using **InnerFlowAsync** actor.
4.  Configure the number of threads by setting the **threadCount** input in the **InnerFlowAsync** actor. The default value is 0, which allows the system to use as many threads as needed.
5.  Add an **InnerFlowJoin** actor to the flow. Pass the **remaining** and **failures** outputs from the **InnerFlowAsync** actor to the corresponding **remaining** and **failures** inputs in the **InnerFlowJoin** actor. This ensures that the load flow waits for all the threads to complete before it closes.![](media/c8f6ab13299300c14f3d3818133e16da.png)
6.  **Transaction Mode**: Controls how API calls are made:
    1.  **SYNC**: API calls are executed sequentially.
    2.  **ASYNC**: API calls are executed asynchronously. During the commit process, the interface ensures that all API calls are successfully completed.

# Changelog

### v3.4.1

- **Changed: all interfaces to the same SAP host share one Max concurrent SAP calls limit**, whatever their client. Before, each client had its own limit, although they use the same SAP work processes. If you have interfaces to several clients on one host, they now share the limit (default 8, or the lowest value set), so parallel loads may be slower: raise the limit on all of them if the SAP system can take it.
- Clearer help text for Max concurrent SAP calls: the default of 8 is a starting point to tune with the SAP Basis team, and calls that SAP itself rejects are not retried.
- Documentation: INSERT empties the columns that are not sent, UPSERT keeps them. Removed the advice that INSERT is faster, which our benchmark did not confirm.

### v3.4.0

- **ASYNC loads share the Max concurrent SAP calls limit.** A load now takes its SAP call slot before it sends a batch, so many loads at once (e.g. TDM table-level partitions on several workers) wait instead of holding batches in memory on threads that wait for a slot. `SapTableLoad`'s `maxConcurrentApiCalls` can be left empty.
- **Max concurrent SAP calls defaults to 8**, also for interfaces saved before the setting existed (they showed 8 in Studio but ran unlimited). Set it to empty or 0 for no limit; raise it for a larger SAP system (about half of its dialog work processes, divided by the number of Fabric nodes).
- Fixed: an ASYNC load could fail with `RejectedExecutionException` when its next batch arrived while the previous thread was still finishing (nearly always with one thread, sometimes with more).
- Fixed: the `TableLoadTest` sample flow set no operation and failed.

### v3.3.0
- **Data-driven table partitions.** TDM table-level partitions are now cut at primary key values read from the table, so they have (almost) equal row counts and work for any key type, including zero-padded and composite keys. `SAP_PARTITION_SIZE` is now the target number of rows per partition (default 100000), and MIN/MAX no longer need to be set. New actor: `SapPartitionFilter`. Fixed: zero-padded keys put almost all rows in partition 1, and wide keys could be read several times.
- **New interface setting: Max concurrent SAP calls** (`maxConcurrentSapCalls`; empty = unlimited). It caps the SAP calls running at once from one Fabric node, across all flows using that SAP system. When several interfaces point at the same system, the lowest value applies. `SapTableLoad`'s `maxConcurrentApiCalls` is capped by it.
- **Fixed date corruption:**
  - SAP's empty date `00000000` was read as 0002-11-30 and written back as `00021128`. It is now read as null, and null is written as `00000000`.
  - `00010101` was written back as `00011230`.
- Fixed: dates could be corrupted when reads and ASYNC loads ran in parallel.
- Dates and times are read in the same time zone as they are written (Fabric's date setting). UTCLONG values are always UTC. Check values only if your Fabric server doesn't run in UTC.
- Fixed: interfaces with different SAP users on the same system shared one SAP session, so calls could run as the wrong user.
- Fixed: two SAP systems with the same table (e.g. ECC and S/4HANA) shared one field layout. Field layouts are now refreshed hourly, so DDIC changes no longer need a restart.
- Fixed: filter values with a quote (e.g. `O'Brien`) broke extracts. All values in filters are now escaped, including parent-row filters, `${@param}` and TDM filters.
- Fixed: an empty column list in `SapGetDataByPartition` failed with "Table X Field". Empty column names are now ignored.
- Fixed: closing a session could close connections still in use by other sessions.
- Auth and filter errors now fail the extract actor itself, instead of the step that consumes its result.
- Discovery: a failed chunk of tables now fails the crawl instead of silently leaving those tables out. A running crawl can be stopped.
- Interface: **SAP Client Id** is now text, and `1` is sent as `001`. **Token** is hidden.
- Extracts share one pool of background threads, so an extract that is never closed no longer leaks a thread.
- Actors: all SAP actors share one badge and palette group. `SapTableLoad.fields` is optional.

### v3.2.2
- **S/4HANA transport 902730** (fields and modify APIs: packed fields are laid out as digits+2, with room for the sign and decimal point). Upgrade the connector to 3.2.2 before installing the transport. The connector detects the transport automatically and keeps working with earlier transports; no new discovery is needed after upgrading.
- With transport 902730, full-width packed values (e.g. DEC 21,7) can be written to SAP, and the catalog captures each field's DDIC data element and domain (`ddicDataElement`, `ddicDomain`) on the next discovery.
- Fixed: a failed final batch was reported as a successful commit. `commit` now fails with the SAP error, so loads that silently lost their last partial batch will now fail.
- Fixed: a failed single-row load could make later loads in the same session fail; two loads of the same table with fields in a different order could put values into the wrong fields.
- Fixed: with **Use String for large decimals** on, DEC 14 and 15-digit fields were extracted as strings on transport 902728 although the catalog declares them as numbers.
- Error messages lead with the actual cause (HTTP status, SAP's own message, a hint for common causes such as credentials, namespace or missing transports) and no longer contain row values or filter values.
- **Debug Logging** now logs only the host, API path, SAP processing time and response size. Payloads, responses, credentials and cookies are never logged.

### v3.2.1
- **Requires connector 3.2.1 or later for S/4HANA transport 902728** (read API: packed fields no longer truncated with `*`). Upgrade the connector before installing the transport; 3.2.0 can write shifted data on loads with it.
- Packed decimals (DEC/CURR/QUAN/DECFLOAT) are extracted exactly as `BigDecimal` instead of `Double`, which lost digits beyond ~15 (e.g. DEC 21,7 timestamps). Whole numbers are still returned as `Long`.
- Numbers are never sent to SAP in scientific notation (loads, TDM table-level filters, parent-row filters). Packed values are rounded half-up to the field's decimals, and a value that doesn't fit its field fails with a clear error naming the field.
- Fixed: loading a table after extracting it in the same process could pad rows with the wrong field widths.
- Fixed: `SapDelete` with `keys` and a full-row `params` map (and `SapTableLoad` with explicit `fields`) failed with "Expected the same amount of fields and values".
- Discovery: one unparseable value no longer stops sampling of the whole table (the value is left empty and logged once); row-count failures are logged as a short warning.
- New optional interface setting **Use String for large decimals** (`largeDecimalAsStr`, default off): decimal fields over 15 digits are cataloged and extracted as exact strings. Takes effect on the next discovery; regenerate affected LU tables.
- Known limitation: full-precision DEC 21,7 values can't be written to SAP yet (rejected with a clear error) until the SAP-side modify API is updated.

### v3.2.0
- Add partitioned TDM table-level extraction: new `SapGetPartitionsNumber` and `SapGetDataByPartition` flows split large SAP tables into parallel partitions. See the [TDM Table-Level Implementation Guide](TDM-TABLE-LEVEL-GUIDE.md).
- Add `SapInPlaceTableLevel` flow and UPSERT support in `SAPLoadTableLevel` for in-place masking updates (as opposed to full delete + load).
- Simplify `SAPLoadTableLevel` to batch and stream records directly through `SapTableLoad` instead of the now-removed `SAPLoadTableLevelAsync` helper flow.
- Fix external interface wiring in `SAPDeleteTableLevel`.

### v3.1.9
- Fixed table record count issue in TDM 9.5 table level.
- Fixed SAP query filter generated from TDM table-level subset task by adding a space before and after a bracket.

### v3.1.8
- Added extensive debug logging throughout the connection and batch processing logic to help diagnose issues
- Redesigned batch state management to support processing multiple tables in parallel (previously could only batch one table at a time)

### v3.1.7
- Fix: `batch()` auto-flushes pending rows when target table changes mid-batch instead of throwing.
- Fix: `execute()` auto-flushes pending batch before single-entry execute instead of throwing.
- Full DDIC type support: SAP semantic types (NUMC, CLNT, LANG, CURR, QUAN, UTCLONG, etc.) are now correctly   
  recognized and mapped. New TR files for S4 are provided along with the extension to support this fix.
- Parse errors during data reading now surface with full context (table, filter, fields) instead of being      
silently lost.
- SYNC batch mode: no longer allocates a thread pool or spawns threads when transactionMode=SYNC; modify API calls run on the calling thread directly.
- Configurable prefetch (SapTableExtract): new boolean input prefetch (default true). Set
to false to fetch pages synchronously without spawning a background thread.

## v3.1.6
- Updated TR files for S4H to fix load isue for UUID column types (RAW X(16, 0)).
- Use thread pool for parallel loads.
- Fix load issue when first field in params is empty.
- Add total processed external in `SAPLoadTableLevel`.

## v3.1.5
- Proper closing of `SapTableQuery` actor.
- Updated TR files for S4H to fix UUID column types (RAW X(16, 0)).
- Treat X/XSTRING/Y as strings.

## v3.1.4
- Fix query builder

## v3.1.3
- Change interface techType to nosql (needed for TDM in non-db tech types)

## v3.1.2
- Handle trailing +/- in special numbers (e.g., currency) during extract

## v3.1.1
- Add "Certificate" property in SAP interface

## v3.1.0
- Support query builder, starting from Fabric 8.4

## v3.0.4
- Remove unnecessary logs in debug mode.
- Fix ConcurrentModificationException in SapTableQuery when parent rows are larger than size param (100).

## v3.0.3
- Fix CSRF token-fetch redirect issue.

## v3.0.2
- Changed the folders structure of TR files.

## v3.0.1
- Fix filtering logic in SAPExtractTableLevel flow.
- Create new SapTableCount actor.

## v3.0.0
- Add TDM templates and table-level flows.
- Renew CSRF token also on 401.
- Enhanced debug logging.
- Fix SapIoMetadata compilation issue.

## v2.0.6
- Fix error handling in table load actor, non-transaction mode.
- Add a public static function `sapSchemasAndTables` for retrieving a mapping of SAP applications to tables.

## v2.0.5
- Fix issue in single-quotes escaping in actor name during creation of LU table populations (faced only in recent Studio 8.2 versions).
  
## v2.0.4
- Fix set-cookie header issue when CSRF is enabled.

## v2.0.3
- Add incrementBy option to SapTableSequence Actor.
- Add support for INT4 data type.

## v2.0.2
- Merge fixes from 1.0.3

## v2.0.1
- Remove validation for minimum required fabric version to allow installing older versions.
## v2.0.0
- Implement crawler rules logic to support Fabric 8.2 (also drops support for Fabric 8.1).

## v1.0.4
- Fix set-cookie header issue when CSRF is enabled.

## v1.0.3
### Changed
- Move README to another git repository.
- Precedence of params / special actor inputs in SapTableLoad. Now the value of a special field input takes precedence over the value in _params_ for the same field. 

### Added
- Option in interface to specify the sap client.
- SAP Sequence actor.

### Fixed
- NPE in result.affectedRows() when an error occurs in SAPTableRead actor.
- Proper handling of additional data types (A, E, G, Y) in SapTableRead.

## v1.0.2
- Fixed handling of type INT8.

## v1.0.1
### Fixed
- Resolved an occasional ConcurrentModificationException that occurred during the transition to the next page while cleaning up the current page.

### Changed
- The CSRF token is now stored for each SAP system host instead of each SapConnection, reducing unnecessary CSRF token fetches.

## v1.0.0
### Fixed
- Removed TDMSourceDbQuery dependency in SapTableQuery actor which caused a compilation error.
- Fixed an issue in SapTableLoad of case-sensitivity in the fields names that caused a SapApiException ("Expected the same amount of fields and values"). This happenned when an item in `fields` param did not exactly match a key of `params` map.
- Added an empty batch check in `SapTableLoad` `commit` method to avoid calling the API without any data. This caused an API failure when there's nothing to commit in the last batch. 
- Resolved an issue causing unnecessary extract API calls when closing an inner flow that returns a `SapExtractResult`, by ensuring the same iterator is always returned instead of creating a new one each time.
- Previously, when a field of type `number` was empty, it was incorrectly converted to `0` instead of `null`. This caused issues when the data was reloaded into the same table, as the SAP API failed because `0` is not a valid timestamp (apparently that specific field represented a timestamp in SAP). 
A check has now been added to correctly handle empty values by returning `null`.

### Added
- New actor `SapTruncate` that can truncate a SAP table.
- Multithreading support for batch loading.
- Introduced several new inputs for SapTableLoad actor:
    - `operation` - Allows selection between `INSERT` and `UPSERT`. Previously, the only supported operation was `UPSERT`. The `INSERT` option, which is functionally similar to performing a delete followed by an insert, offers improved performance compared to `UPSERT`.
    - `transactionMode` - accepts one of two predefined values: `SYNC` for synchronous execution, where batch-load APIs are executed one at a time, or `ASYNC` for asynchronous execution, enabling concurrent batch-load API executions.
    - `maxConcurrentApiCalls` (default: 20) applies only in `ASYNC` mode. When the limit is reached, the oldest API call must finish before submitting a new batch. 
- Added support for CSRF validation - can be turned on/off in the interface settings.

### Changed
- Updated the fetching logic in the extraction process to prefetch the next page asynchronously immediately after fetching the current page, ensuring no delay when the next page is requested.
- Refactoring and minor performance enhancements in SapTableLoad actor.
- Values of `params` in SapTableLoad actor now take precedence over additional actor inputs.

## v0.0.9
- Added TR files for S4HANA and ECC (Z/ZY namespaces) systems under project-resources.

## v0.0.8
### Fixed
- Changed catalog field property "Decimal Precision" to "decimalPrecision" following a discovery job failure in Fabric Studio: 8.1.0-14, Fabric: 8.1.1_12.
- Changed the sqlite and catalog data type mapping for date and time to VARCHAR when the flag "Use String for Date/Time" is set. This changes the type of Date/Time fields to TEXT in the LU tables which are created automatically based on the Catalog, as it was failing in the population when trying to insert a string into a Date or Time field. 

## v0.0.7
### Fixed
- Move changelog file content to README due to navigation issue between the files.

## v0.0.6

### Added
- A flag in the SAP interface which provides the ability to treat SAP dates and times as either a string or a java.sql.Date/Time

### Fixed
- Overriding fetch size in the extract actor - was taking it always from the interface.

## v0.0.5

### Fixed
- Enhanced the performance of `SapTableQuery` in case `parentRows` is empty
- Update the result count in `SapTableQuery` to ensure it reflects accurately in the `_k2_objects_info` table.
