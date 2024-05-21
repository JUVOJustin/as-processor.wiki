## Overview
The general process of importing CSV files involves several steps to ensure efficient handling of large datasets. This document outlines these steps and provides guidance on creating custom CSV sync/import functionality.

## Import Process

### Step 1: Getting the Source CSV File
Begin by obtaining the source CSV file that you wish to import.

### Step 2: Splitting the CSV File into Chunks
The CSV file is split into smaller chunks to facilitate easier processing. By default, each chunk contains 5000 lines and is stored in the `tmp` folder. Each chunk file includes the header from the original CSV.

### Step 3: Processing Each Chunk
Each chunk is processed as an individual [Action Scheduler](https://actionscheduler.org/) job. The [league/csv](https://csv.thephpleague.com/) library is used to read the CSV data efficiently.

## Creating a Custom CSV Sync/Import

To create a custom CSV sync, you need to extend the `CSV_Sync` class and implement specific methods to define the sync behavior.

### Required Methods

#### `function get_sync_name(): string`
This method should return the name of the sync as a simple string. This name is used to identify the sync operation.

#### `protected function get_source_csv_path(): string`
This method is responsible for obtaining the source CSV file and returning the file path. The returned path is used to split the CSV into chunks.

#### `abstract function process_chunk_data(\Generator $chunkData): void`
This method handles the core processing logic. Each row of the CSV chunk is passed as a generator. Implement a loop within this method to process each row of the chunk.

### Optional Class Variables

To customize the behavior of your CSV sync, you can specify the following optional class variables:

- `protected int $chunkSize = 5000;`
  - Defines the number of lines per chunk.
- `protected string $delimiter = ',';`
  - Specifies the delimiter used in the CSV file.
- `protected bool $hasHeader = true;`
  - Indicates whether the CSV file includes a header row.
- `protected string $srcEncoding = "";`
  - Sets the source encoding of the CSV file.

By adjusting these variables, you can tailor the CSV sync process to meet your specific requirements.

## Example Implementation

Below is an example implementation of a custom CSV sync class:

```php
class MyCustomCSVSync extends CSV_Sync {

    protected string $delimiter = "\t";
    protected int $chunkSize = 50;
    protected string $srcEncoding = "Windows-1252";
    
    function get_sync_name(): string {
        return 'My Custom CSV Sync';
    }

    protected function get_source_csv_path(): string {
        // Logic to obtain and return the CSV file path
        return '/path/to/my/csvfile.csv';
    }

    function process_chunk_data(\Generator $chunkData): void {
        foreach ($chunkData as $row) {
            // Process each row of the chunk
        }
    }
}