# Description
The extractor is the first step in the ETL process, responsible for pulling data from a source, such as a database, CSV or JSON file, API, or web service. 


# Requirements 
1. An extractor should be implemented in a generic way, allowing it to be reused for different types of ETL processes. For example, an
extractor for a CSV file could be used to extract data from any CSV file, regardless of its content. 
1. Each extractor\<T\> should be interchangeable for any other extractor\<T\>. This allows you application to swap extractors as compile time or runtime making your ETL more flexible.
1. An extractor is responsible for handling any exceptions that may occur during the extraction process, including but not limited to network issues, data format errors, or source unavailability. The extractor should be resilient and capable of retrying operations in case of transient failures. 
1. The extracted data is returned as an asynchronous stream of type TSource, allowing for efficient processing by the transformer and loader components of the ETL pipeline. Whenever possible, the extractor should retrieve 1 item at a time. Note that for performance reasons it may be necessary to load more than one item at a time and buffer them until they are requested. However, the extractor should not retrieve large amounts of data which will consume large amounts of memory and other resources and delay processing of the first item
1. Ideally, the extractor should **not** do any transformation of the data. Transforming the data is the responsibility of the transformer.  Its sole responsibility is to retrieve data from the source and provide it in its raw form to the next step in the ETL process. However, occasionally, some minimal transformation may be necessary to ensure the data is in a suitable format for further
processing. For example, a JSON extractor might read a file of JSON and deserialize it into a list of objects, which would then be passed to the transformer for further processing.


# Interfaces

## IExtractAsync

### Type Parameters
TSource The type of elements being returned. This represents your source data.

### Methods

| Method | Description |
|--------|-------------|
| `ExtractAsync()` | Extracts data from the source asynchronously |


### ExtractAsync\<TSource\>
Extracts data from the source by enumerating it asynchronously.

### Parameters
none

### Returns
`IAsyncEnumerable<TSource>` 
 An asynchronous stream of items of type TSource, representing the extracted data.

### Applies to
 | Version |
 |---------|
 | 1.0 |

    
## IExtractWithCancellationAsync

### Type Parameters
TSource The type of elements being returned. This represents your source data.

### Methods

| Method | Description |
|--------|-------------|
| `ExtractAsync(CancellationToken cancellationToken)` | Extracts data from the source asynchronously with the ability to cancel |


### ExtractAsync\<TSource\>
Extracts data from the source by enumerating it asynchronously.

### Parameters
`cancellationToken` CancellationToken The token to monitor for cancellation requests.

### Returns
`IAsyncEnumerable\<TSource\>` An asynchronous stream of items of type TSource, representing the extracted data.

### Applies to
 | Version |
 |---------|
 | 1.0 |

    

## IExtractWithProgressAsync\<TSource, TProgress\>

### Type Parameters
TSource The type of elements being returned. This represents your source data.

TProgress The type of object being used to report progress

### Methods

| Method | Description |
|--------|-------------|
| `ExtractAsync(IProgress<TProgress> progress)` | Extracts data from the source asynchronously reporting progress |


### ExtractAsync\<TSource\>
Extracts data from the source by enumerating it asynchronously.

### Parameters
`progress` IProgress\<TProgress\> A object that will be used to report the current progress of the extractor

### Returns
`IAsyncEnumerable<TSource>` An asynchronous stream of items of type TSource, representing the extracted data.

### Applies to
 | Version |
 |---------|
 | 1.0 |

    
## IExtractWithProgressAndCancellationAsync\<TSource, TProgress\>

### Type Parameters
TSource The type of elements being returned. This represents your source data.

TProgress The type of object being used to report progress

### Methods

| Method | Description |
|--------|-------------|
| `ExtractAsync(IProgress<TProgress> progress, CancellationToken cancellationToken)` | Extracts data from the source asynchronously reporting progress with the ability to cancel |


### ExtractAsync\<TSource\>
Extracts data from the source by enumerating it asynchronously.

### Parameters
`progress` IProgress\<TProgress\> A object that will be used to report the current progress of the extractor

`cancellationToken` CancellationToken The token to monitor for cancellation requests.


### Returns
`IAsyncEnumerable<TSource>` An asynchronous stream of items of type TSource, representing the extracted data.

### Applies to
 | Version |
 |---------|
 | 1.0 |


# Base Classes

## ExtractorBase

### Definition
Provides an abstract base class that implements `IExtractAsync`, `IExtractWithCancellationAsync`, `IExtractWithProgressAsync`, and `IExtractWithProgressAndCancellationAsync` with basic functionality allowing for quickly building user defined extractors


### Type Parameters
TSource The type of elements being returned. This represents your source data.

TProgress The type of object being used to report progress


### Constructors
| Method | Description |
|--------|-------------|
|ExtractorBase()|Initializes a new instance of the class

### Methods

| Method | Description |
|--------|-------------|
| `ExtractAsync()` | Extracts data from the source asynchronously |
| `ExtractAsync(CancellationToken cancellationToken)` | Extracts data from the source asynchronously with the ability to cancel |
| `ExtractAsync(IProgress\<TProgress\> progress)` | Extracts data from the source asynchronously reporting progress |
| `ExtractAsync(IProgress\<TProgress\> progress, CancellationToken cancellationToken)` | Extracts data from the source asynchronously reporting progress with the ability to cancel |


### ExtractAsync()
Extracts data from the source by enumerating it asynchronously.

### Parameters
none

### Returns
`IAsyncEnumerable<TSource>` An asynchronous stream of items of type TSource, representing the extracted data.


### ExtractAsync(CancellationToken cancellationToken)

Extracts data from the source by enumerating it asynchronously with the ability to cancel.

### Parameters
`cancellationToken` CancellationToken The token to monitor for cancellation requests.

### Returns
`IAsyncEnumerable<TSource>` An asynchronous stream of items of type TSource, representing the extracted data.


## ExtractAsync(IProgress\<TProgress\> progress)

Extracts data from the source by enumerating it asynchronously periodically reporting progress.

### Parameters
`progress` IProgress\<TProgress\> An object that will be used to report the current progress of the extractor

### Returns
`IAsyncEnumerable<TSource>` An asynchronous stream of items of type TSource, representing the extracted data.

    
## ExtractAsync(IProgress\<TProgress\> progress, CancellationToken cancellationToken)

### Parameters
`progress` IProgress\<TProgress\> An object that will be used to report the current progress of the extractor

`cancellationToken` CancellationToken The token to monitor for cancellation requests.

### Returns
`IAsyncEnumerable<TSource>` An asynchronous stream of items of type TSource, representing the extracted data.

### Applies to
 | Version |
 |---------|
 | 1.0 |
