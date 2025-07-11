# Extractor

## Description
The extractor is the first step in the ETL process, responsible for pulling data from a source, such as a database, CSV or JSON file, API, or web service. 


## Requirements 
1. An extractor should be implemented in a generic way, allowing it to be reused for different types of ETL processes. For example, an
extractor for a CSV file could be used to extract data from any CSV file, regardless of its content. 
1. Each extractor<T> should be interchangeable for any other extractor<T>. This allows you application to swap extractors as compile time or runtime making your ETL more flexible.
1. An extractor is responsible for handling any exceptions that may occur during the extraction process, including but not limited to network issues, data format errors, or source unavailability. The extractor should be resilient and capable of retrying operations in case of transient failures. 
1. The extracted data is returned as an asynchronous stream of type TSource, allowing for efficient processing by the transformer and loader components of the ETL pipeline. Whenever possible, the extractor should retrieve 1 item at a time. Note that for performance reasons it may be necessary to load more than one item at a time and buffer them until they are requested. However, the extractor should not retrieve large amounts of data which will consume large amounts of memory and other resources and delay processing of the first item
1. Ideally, the extractor should **not** do any transformation of the data. Transforming the data is the responsibility of the transformer.  Its sole responsibility is to retrieve data from the source and provide it in its raw form to the next step in the ETL process. However, occasionally, some minimal transformation may be necessary to ensure the data is in a suitable format for further
processing. For example, a JSON extractor might read a file of JSON and deserialize it into a list of objects, which would then be passed to the transformer for further processing.


## ExtractAsync Method

#### Overloads

| Method | Description |
|--------|-------------|
| `ExtractAsync()` | Extracts data from the source asynchronously |
| `ExtractAsync(CancellationToken cancellationToken)` | Extracts data from the source asynchronously with cancellation support |
| `ExtractAsync(IProgress<TProgress> progress)` | Extracts data from the source asynchronously with progress reporting |
| `ExtractAsync(IProgress<TProgress> progress, CancellationToken cancellationToken)` | Extracts data from the source asynchronously with progress reporting and cancellation support |


#### ExtractAsync\<TSource\>
Extracts data from the source by enumerating it asynchronously.

##### Parameters
none

##### Returns
`IAsyncEnumerable<TSource>>` 
 An asynchronous stream of items of type TSource, representing the extracted data.

 #### Applies to
 | Version |
 |---------|
 | 1.0 |

    
### Interfaces

### IExtractAsync\<TOut\>
- `Task<IEnumerable<TOut>> ExtractAsync();`

---

### IExtractWithCancellationAsync\<TOut\>
- `Task<IEnumerable<TOut>> ExtractAsync(CancellationToken cancellationToken);`

---

### IExtractWithProgressAsync\<TOut, TProgress\>
- `Task<IEnumerable<TOut>> ExtractAsync(IProgress<TProgress> progress);`

---

### IExtractWithProgressAndCancellationAsync\<TOut, TProgress\>
- `Task<IEnumerable<TOut>> ExtractAsync(IProgress<TProgress> progress, CancellationToken cancellationToken);`

---

### ITransformAsync\<TIn, TOut\>
- `Task<IEnumerable<TOut>> TransformAsync(IEnumerable<TIn> input);`

---

### ITransformWithCancellationAsync\<TIn, TOut\>
- `Task<IEnumerable<TOut>> TransformAsync(IEnumerable<TIn> input, CancellationToken cancellationToken);`

---

### ITransformWithProgressAsync\<TIn, TOut, TProgress\>
- `Task<IEnumerable<TOut>> TransformAsync(IEnumerable<TIn> input, IProgress<TProgress> progress);`

---

### ITransformWithProgressAndCancellationAsync\<TIn, TOut, TProgress\>
- `Task<IEnumerable<TOut>> TransformAsync(IEnumerable<TIn> input, IProgress<TProgress> progress, CancellationToken cancellationToken);`

---

### ILoadAsync\<TIn\>
- `Task LoadAsync(IEnumerable<TIn> input);`

---

### ILoadWithCancellationAsync\<TIn\>
- `Task LoadAsync(IEnumerable<TIn> input, CancellationToken cancellationToken);`

---

### ILoadWithProgressAsync\<TIn, TProgress\>
- `Task LoadAsync(IEnumerable<TIn> input, IProgress<TProgress> progress);`

---

### ILoadWithProgressAndCancellationAsync\<TIn, TProgress\>
- `Task LoadAsync(IEnumerable<TIn> input, IProgress<TProgress> progress, CancellationToken cancellationToken);`


***
