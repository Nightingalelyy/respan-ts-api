# Reference
## Spans
<details><summary><code>client.spans.<a href="/src/api/resources/spans/client/Client.ts">createSpan</a>({ ...params }) -> Respan.CreateSpanResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a span representing a single LLM interaction. Spans are the core data unit in Respan — every LLM call, agent step, or tool invocation is stored as a span.

Span size limit: 20MB per payload.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.spans.createSpan({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateSpanRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SpansClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.spans.<a href="/src/api/resources/spans/client/Client.ts">listSpans</a>({ ...params }) -> core.Page&lt;Record&lt;string, unknown&gt;, Respan.ListSpansResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve spans matching the specified filters with pagination. Supports filtering by any span field, URL-based quick filters, and sorting by evaluator scores. See [Filters API Reference](/docs/api-reference/reference/filters-api-reference) for full filter syntax.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.spans.listSpans({
    Authorization: "Bearer sk_live_xxxxx",
    sort_by: "-cost",
    start_time: "2025-01-01T00:00:00Z",
    end_time: "2025-01-31T23:59:59Z",
    environment: "production",
    include_fields: "customer_identifier,model,cost,latency",
    operator: "AND"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.spans.listSpans({
    Authorization: "Bearer sk_live_xxxxx",
    sort_by: "-cost",
    start_time: "2025-01-01T00:00:00Z",
    end_time: "2025-01-31T23:59:59Z",
    environment: "production",
    include_fields: "customer_identifier,model,cost,latency",
    operator: "AND"
});
while (page.hasNextPage()) {
    page = page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListSpansRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SpansClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.spans.<a href="/src/api/resources/spans/client/Client.ts">retrieveSpan</a>({ ...params }) -> Respan.RetrieveSpanResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a span by its unique ID. Returns the full span including input, output, metrics, metadata, trace context, evaluation scores, and credit/budget info (`limit_info`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.spans.retrieveSpan({
    Authorization: "Bearer sk_live_xxxxx",
    unique_id: "unique_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveSpanRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SpansClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.spans.<a href="/src/api/resources/spans/client/Client.ts">patchLogSpan</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable fields of a span. Supports pinning for infinite retention, user feedback, text annotations, and metadata (merged with existing metadata).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.spans.patchLogSpan({
    Authorization: "Bearer sk_live_xxxxx",
    unique_id: "unique_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.PatchLogSpanRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SpansClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.spans.<a href="/src/api/resources/spans/client/Client.ts">getSpansSummary</a>({ ...params }) -> Respan.GetSpansSummaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get aggregated statistics for spans matching the given filters. Uses the same filters and query parameters as [List spans](/docs/api-reference/observe/logs/list-spans).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.spans.getSpansSummary({
    Authorization: "Bearer sk_live_xxxxx",
    start_time: "2025-01-01T00:00:00Z",
    end_time: "2025-01-31T23:59:59Z",
    environment: "production"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.GetSpansSummaryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SpansClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.spans.<a href="/src/api/resources/spans/client/Client.ts">ingestSpansFromTraces</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Ingest an array of spans as a trace. Each span uses the same fields as [Create span](/docs/api-reference/observe/logs/create-span), plus `span_unique_id` to identify each span within the trace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.spans.ingestSpansFromTraces({
    Authorization: "Bearer sk_live_xxxxx",
    body: [{
            trace_unique_id: "trace_abc123",
            span_unique_id: "span_xyz789"
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.IngestSpansFromTracesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SpansClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Traces
<details><summary><code>client.traces.<a href="/src/api/resources/traces/client/Client.ts">ingestTracesViaOtlp</a>({ ...params }) -> Respan.IngestTracesViaOtlpResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send traces using the standard [OTLP/HTTP](https://opentelemetry.io/docs/specs/otlp/) protocol. Any OpenTelemetry-compatible SDK can export directly to this endpoint. Accepts both `application/json` and `application/x-protobuf` content types.

For the easiest setup, use the [Respan tracing SDK](/docs/sdks/python-sdk/overview) or the [OpenTelemetry integration](/docs/integrations/opentelemetry) which auto-configures the exporter.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.traces.ingestTracesViaOtlp({
    Authorization: "Bearer sk_live_xxxxx",
    resourceSpans: [{}]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.IngestTracesViaOtlpRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TracesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.traces.<a href="/src/api/resources/traces/client/Client.ts">list</a>({ ...params }) -> Respan.TracesListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a paginated list of traces matching your filters. See [Filters API Reference](/docs/api-reference/reference/filters-api-reference) for filter syntax.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.traces.list({
    Authorization: "Bearer sk_live_xxxxx",
    sort_by: "-total_cost",
    start_time: "2025-01-01T00:00:00Z",
    end_time: "2025-01-31T23:59:59Z",
    environment: "production"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.TracesListRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TracesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.traces.<a href="/src/api/resources/traces/client/Client.ts">retrieveTrace</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a trace by its ID, including the complete span tree with full input/output for all spans.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.traces.retrieveTrace({
    Authorization: "Bearer sk_live_xxxxx",
    trace_unique_id: "trace_unique_id",
    environment: "production"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveTraceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TracesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.traces.<a href="/src/api/resources/traces/client/Client.ts">deleteTrace</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a trace and all its spans by `trace_unique_id`. Removes data from both raw span storage and the aggregated trace table.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.traces.deleteTrace({
    Authorization: "Bearer sk_live_xxxxx",
    trace_unique_id: "trace_unique_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteTraceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TracesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.traces.<a href="/src/api/resources/traces/client/Client.ts">retrieveTracesSummary</a>({ ...params }) -> Respan.RetrieveTracesSummaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get aggregated statistics for traces matching your filters. Uses the same filters and query parameters as [List traces](/docs/api-reference/observe/traces/list-traces).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.traces.retrieveTracesSummary({
    Authorization: "Bearer sk_live_xxxxx",
    start_time: "2025-01-01T00:00:00Z",
    end_time: "2025-01-31T23:59:59Z",
    environment: "production"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveTracesSummaryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TracesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.traces.<a href="/src/api/resources/traces/client/Client.ts">bulkDeleteTraces</a>({ ...params }) -> Respan.BulkDeleteTracesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete multiple traces matching the given filters. Uses the same filter format as [List traces](/docs/api-reference/observe/traces/list-traces). Returns the count of deleted traces.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.traces.bulkDeleteTraces({
    Authorization: "Bearer sk_live_xxxxx",
    filters: {
        customer_identifier: {
            operator: "",
            value: ["user_123"]
        },
        model: {
            operator: "",
            value: ["gpt-4o"]
        },
        cost: {
            operator: "gte",
            value: [0.01]
        }
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.BulkDeleteTracesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TracesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.traces.<a href="/src/api/resources/traces/client/Client.ts">ingestTracesFromLogs</a>({ ...params }) -> Respan.IngestTracesFromLogsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Ingest a batch of spans to construct traces. Spans with the same `trace_unique_id` are grouped into a single trace. Parent-child relationships are inferred via `span_parent_id`. For new integrations, prefer [Create a trace (OTLP)](/docs/api-reference/observe/traces/create-a-trace-otlp).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.traces.ingestTracesFromLogs({
    Authorization: "Bearer sk_live_xxxxx",
    body: [{
            trace_unique_id: "trace_abc123",
            span_unique_id: "span_001"
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.IngestTracesFromLogsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TracesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Health
<details><summary><code>client.health.<a href="/src/api/resources/health/client/Client.ts">check</a>({ ...params }) -> Respan.HealthCheckResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Check API availability.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.health.check({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.HealthCheckRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `HealthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Threads
<details><summary><code>client.threads.<a href="/src/api/resources/threads/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Respan.ThreadsListResponse.Results.Item, Respan.ThreadsListResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve threads matching the specified filters with pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.threads.list({
    Authorization: "Bearer sk_live_xxxxx"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.threads.list({
    Authorization: "Bearer sk_live_xxxxx"
});
while (page.hasNextPage()) {
    page = page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ThreadsListRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ThreadsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users
<details><summary><code>client.users.<a href="/src/api/resources/users/client/Client.ts">search</a>({ ...params }) -> core.Page&lt;Respan.UsersSearchResponse.Results.Item, Respan.UsersSearchResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve customers matching the specified filters with pagination. See [Filters API Reference](/docs/api-reference/reference/filters-api-reference) for filter syntax.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.users.search({
    Authorization: "Bearer sk_live_xxxxx"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.users.search({
    Authorization: "Bearer sk_live_xxxxx"
});
while (page.hasNextPage()) {
    page = page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UsersSearchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `UsersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="/src/api/resources/users/client/Client.ts">retrieveUser</a>({ ...params }) -> Respan.RetrieveUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a customer by their identifier. Returns usage stats, budgets, and metadata.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.users.retrieveUser({
    Authorization: "Bearer sk_live_xxxxx",
    customer_identifier: "customer_identifier"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveUserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `UsersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="/src/api/resources/users/client/Client.ts">deleteUser</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a customer by their identifier. This action is irreversible.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.users.deleteUser({
    Authorization: "Bearer sk_live_xxxxx",
    customer_identifier: "customer_identifier"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteUserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `UsersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="/src/api/resources/users/client/Client.ts">updateUser</a>({ ...params }) -> Respan.UpdateUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a customer profile. Supports name, email, metadata, and budget settings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.users.updateUser({
    Authorization: "Bearer sk_live_xxxxx",
    customer_identifier: "customer_identifier"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdateUserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `UsersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Gateway
<details><summary><code>client.gateway.<a href="/src/api/resources/gateway/client/Client.ts">createChatCompletion</a>({ ...params }) -> Respan.CreateChatCompletionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send a chat completion request through the Respan gateway. Supports 250+ models across OpenAI, Anthropic, Google, Azure, and more with automatic logging, fallbacks, and caching.

Accepts all [OpenAI chat completion parameters](https://platform.openai.com/docs/api-reference/chat). Respan-specific parameters can be passed three ways:
1. **Top-level body fields** - add directly to the request body
2. **Nested under `respan_params`** - explicit namespacing to avoid conflicts
3. **Header `X-Respan-Params`** - base64-encoded JSON header

Merge order: header > `respan_params` > top-level fields.

When using the OpenAI SDK, pass Respan parameters via `extra_body`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.gateway.createChatCompletion({
    Authorization: "Bearer sk_live_xxxxx",
    messages: ["messages"],
    model: "gpt-4o"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateChatCompletionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GatewayClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gateway.<a href="/src/api/resources/gateway/client/Client.ts">createResponse</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send a response request through the Respan gateway using the OpenAI Responses API format. Supports streaming, tool use, and prompt management.

Respan parameters can be passed the same way as [Create chat completion](/docs/api-reference/develop/gateway/create-chat-completion): top-level fields, nested under `respan_params`, or via `X-Respan-Params` header.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.gateway.createResponse({
    Authorization: "Bearer sk_live_xxxxx",
    model: "gpt-4o",
    input: "input"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateResponseRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `GatewayClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## OpenAI Batch
<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">listFiles</a>({ ...params }) -> Respan.ListFilesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all uploaded files.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.openAiBatch.listFiles({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListFilesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OpenAiBatchClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">uploadFile</a>({ ...params }) -> Respan.UploadFileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Upload a JSONL file for batch processing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.openAiBatch.uploadFile({
    file: fs.createReadStream("/path/to/your/file"),
    Authorization: "Bearer sk_live_xxxxx",
    purpose: "batch"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UploadFileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OpenAiBatchClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">retrieveFile</a>({ ...params }) -> Respan.RetrieveFileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve metadata for a specific file.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.openAiBatch.retrieveFile({
    Authorization: "Bearer sk_live_xxxxx",
    file_id: "file_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveFileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OpenAiBatchClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">deleteFile</a>({ ...params }) -> Respan.DeleteFileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an uploaded file.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.openAiBatch.deleteFile({
    Authorization: "Bearer sk_live_xxxxx",
    file_id: "file_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteFileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OpenAiBatchClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">retrieveFileContent</a>({ ...params }) -> core.BinaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Download the content of a file. For batch output files, returns JSONL with results for each request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.openAiBatch.retrieveFileContent({
    Authorization: "authorization",
    file_id: "file_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveFileContentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OpenAiBatchClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">listBatches</a>({ ...params }) -> Respan.ListBatchesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List batch processing jobs with pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.openAiBatch.listBatches({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListBatchesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OpenAiBatchClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">createBatch</a>({ ...params }) -> Respan.CreateBatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new batch processing job from an uploaded JSONL file.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.openAiBatch.createBatch({
    Authorization: "Bearer sk_live_xxxxx",
    input_file_id: "file-abc123",
    endpoint: "/v1/chat/completions",
    completion_window: "24h"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateBatchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OpenAiBatchClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">retrieveBatch</a>({ ...params }) -> Respan.RetrieveBatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of a batch processing job.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.openAiBatch.retrieveBatch({
    Authorization: "Bearer sk_live_xxxxx",
    batch_id: "batch_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveBatchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OpenAiBatchClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">cancelBatch</a>({ ...params }) -> Respan.CancelBatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel an in-progress batch. Already completed requests in the batch are not affected.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.openAiBatch.cancelBatch({
    Authorization: "Bearer sk_live_xxxxx",
    batch_id: "batch_id",
    body: {
        "key": "value"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CancelBatchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OpenAiBatchClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Multimodal
<details><summary><code>client.multimodal.<a href="/src/api/resources/multimodal/client/Client.ts">embeddings</a>({ ...params }) -> Respan.EmbeddingsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create embeddings through the Respan gateway with automatic logging.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.multimodal.embeddings({
    Authorization: "Bearer sk_live_xxxxx",
    model: "text-embedding-3-small",
    input: "Hello world"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.EmbeddingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MultimodalClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.multimodal.<a href="/src/api/resources/multimodal/client/Client.ts">speechToText</a>({ ...params }) -> Respan.SpeechToTextResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Transcribe audio to text through the Respan gateway with automatic logging.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.multimodal.speechToText({
    file: fs.createReadStream("/path/to/your/file"),
    Authorization: "Bearer sk_live_xxxxx",
    model: "whisper-1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.SpeechToTextRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MultimodalClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.multimodal.<a href="/src/api/resources/multimodal/client/Client.ts">textToSpeech</a>({ ...params }) -> core.BinaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Convert text to speech through the Respan gateway with automatic logging.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.multimodal.textToSpeech({
    Authorization: "authorization",
    model: "tts-1",
    input: "input",
    voice: "alloy"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.TextToSpeechRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MultimodalClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.multimodal.<a href="/src/api/resources/multimodal/client/Client.ts">assemblyaiIntegration</a>({ ...params }) -> Respan.AssemblyaiIntegrationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve an AssemblyAI transcript by ID. Proxied through Respan for logging.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.multimodal.assemblyaiIntegration({
    Authorization: "Bearer sk_live_xxxxx",
    "X-Assemblyai-Api-Key": "X-Assemblyai-Api-Key",
    transcript_id: "transcript_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.AssemblyaiIntegrationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `MultimodalClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Prompts
<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">listPrompts</a>({ ...params }) -> Respan.ListPromptsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List prompts with pagination and sorting.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.listPrompts({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListPromptsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">createPrompt</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new prompt template.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.createPrompt({
    Authorization: "Bearer sk_live_xxxxx",
    name: "customer_support"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreatePromptRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">retrievePrompt</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a single prompt by ID, including its current deployed version.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.retrievePrompt({
    Authorization: "Bearer sk_live_xxxxx",
    prompt_id: "prompt_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrievePromptRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">deletePrompt</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a prompt and all its versions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.deletePrompt({
    Authorization: "Bearer sk_live_xxxxx",
    prompt_id: "prompt_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeletePromptRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">updatePrompt</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a prompt's name or description.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.updatePrompt({
    Authorization: "Bearer sk_live_xxxxx",
    prompt_id: "prompt_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdatePromptRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">retrieveVersions</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all versions of a prompt.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.retrieveVersions({
    Authorization: "Bearer sk_live_xxxxx",
    prompt_id: "prompt_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveVersionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">createVersion</a>({ ...params }) -> Respan.CreateVersionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new version of a prompt. Use `{{variable_name}}` syntax in messages to define template variables.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.createVersion({
    Authorization: "Bearer sk_live_xxxxx",
    prompt_id: "prompt_id",
    messages: ["messages"],
    model: "gpt-4o"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateVersionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">retrievePromptVersion</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific version of a prompt.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.retrievePromptVersion({
    Authorization: "Bearer sk_live_xxxxx",
    prompt_id: "prompt_id",
    version: "version"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrievePromptVersionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">deleteVersion</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a specific prompt version. Cannot delete the currently deployed version.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.deleteVersion({
    Authorization: "Bearer sk_live_xxxxx",
    prompt_id: "prompt_id",
    version: "version"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteVersionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">updatePromptVersion</a>({ ...params }) -> Respan.UpdatePromptVersionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a prompt version's messages, model, parameters, or deploy it as the live version.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.updatePromptVersion({
    Authorization: "Bearer sk_live_xxxxx",
    prompt_id: "prompt_id",
    version: "version"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdatePromptVersionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">commitDraftVersion</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Commit the current prompt version with a description message.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.commitDraftVersion({
    Authorization: "Bearer sk_live_xxxxx",
    prompt_id: "prompt_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CommitDraftVersionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">deployCommittedVersion</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deploy a specific version as the live version. All API calls referencing this prompt will use the deployed version.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.deployCommittedVersion({
    Authorization: "Bearer sk_live_xxxxx",
    prompt_id: "prompt_id",
    version: 3
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeployCommittedVersionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">getPromptsSummary</a>({ ...params }) -> Respan.GetPromptsSummaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get aggregated summary statistics for all prompts.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.getPromptsSummary({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.GetPromptsSummaryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">getPromptsSummaryWithFilters</a>({ ...params }) -> Respan.GetPromptsSummaryWithFiltersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get aggregated summary statistics for prompts matching the given filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.prompts.getPromptsSummaryWithFilters({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.GetPromptsSummaryWithFiltersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PromptsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Testsets
<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">createTestset</a>({ ...params }) -> Respan.CreateTestsetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new testset for evaluation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.testsets.createTestset({
    Authorization: "Bearer sk_live_xxxxx",
    name: "QA Test Set"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateTestsetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TestsetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">listTestsets</a>({ ...params }) -> Respan.ListTestsetsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List testsets with optional filtering.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.testsets.listTestsets({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListTestsetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TestsetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">retrieveTestset</a>({ ...params }) -> Respan.RetrieveTestsetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a testset by ID, including column definitions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.testsets.retrieveTestset({
    Authorization: "Bearer sk_live_xxxxx",
    testset_id: "testset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveTestsetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TestsetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">deleteTestset</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a testset and all its rows.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.testsets.deleteTestset({
    Authorization: "Bearer sk_live_xxxxx",
    testset_id: "testset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteTestsetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TestsetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">updateTestset</a>({ ...params }) -> Respan.UpdateTestsetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a testset's name, description, or starred status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.testsets.updateTestset({
    Authorization: "Bearer sk_live_xxxxx",
    testset_id: "testset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdateTestsetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TestsetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">listTestsetRows</a>({ ...params }) -> Respan.ListTestsetRowsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all rows in a testset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.testsets.listTestsetRows({
    Authorization: "Bearer sk_live_xxxxx",
    testset_id: "testset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListTestsetRowsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TestsetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">createTestsetRows</a>({ ...params }) -> Respan.CreateTestsetRowsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Add rows to a testset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.testsets.createTestsetRows({
    Authorization: "Bearer sk_live_xxxxx",
    testset_id: "testset_id",
    body: [{}]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateTestsetRowsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TestsetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">deleteTestsetRow</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a specific row from a testset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.testsets.deleteTestsetRow({
    Authorization: "Bearer sk_live_xxxxx",
    testset_id: "testset_id",
    row_index: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteTestsetRowRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TestsetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">updateTestsetRow</a>({ ...params }) -> Respan.UpdateTestsetRowResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a specific row in a testset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.testsets.updateTestsetRow({
    Authorization: "Bearer sk_live_xxxxx",
    testset_id: "testset_id",
    row_index: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdateTestsetRowRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TestsetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Experiments
<details><summary><code>client.experiments.<a href="/src/api/resources/experiments/client/Client.ts">createExperiment</a>({ ...params }) -> Respan.CreateExperimentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new experiment with workflows. Supports custom (submit results via API), completion (auto-run LLM calls), and prompt (test prompt versions) workflow types.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.experiments.createExperiment({
    Authorization: "Bearer sk_live_xxxxx",
    name: "model-comparison",
    dataset_id: "ds_abc123"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateExperimentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ExperimentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.experiments.<a href="/src/api/resources/experiments/client/Client.ts">searchExperiment</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search experiments with filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.experiments.searchExperiment({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.SearchExperimentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ExperimentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.experiments.<a href="/src/api/resources/experiments/client/Client.ts">retrieveExperiment</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve an experiment by ID, including its workflows and configuration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.experiments.retrieveExperiment({
    Authorization: "Bearer sk_live_xxxxx",
    experiment_id: "experiment_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveExperimentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ExperimentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.experiments.<a href="/src/api/resources/experiments/client/Client.ts">deleteExperiment</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an experiment and all its results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.experiments.deleteExperiment({
    Authorization: "Bearer sk_live_xxxxx",
    experiment_id: "experiment_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteExperimentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ExperimentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.experiments.<a href="/src/api/resources/experiments/client/Client.ts">searchExperimentSpans</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search experiment spans with filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.experiments.searchExperimentSpans({
    Authorization: "Bearer sk_live_xxxxx",
    experiment_id: "experiment_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.SearchExperimentSpansRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ExperimentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.experiments.<a href="/src/api/resources/experiments/client/Client.ts">retrieveExperimentSpan</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a single span (result) from an experiment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.experiments.retrieveExperimentSpan({
    Authorization: "Bearer sk_live_xxxxx",
    experiment_id: "experiment_id",
    log_id: "log_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveExperimentSpanRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ExperimentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.experiments.<a href="/src/api/resources/experiments/client/Client.ts">updateExperimentSpan</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a span in an experiment. Supports updating output, metadata, and scores.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.experiments.updateExperimentSpan({
    Authorization: "Bearer sk_live_xxxxx",
    experiment_id: "experiment_id",
    log_id: "log_id",
    body: {
        "key": "value"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdateExperimentSpanRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ExperimentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.experiments.<a href="/src/api/resources/experiments/client/Client.ts">getExperimentSpansSummary</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get aggregated statistics for spans in an experiment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.experiments.getExperimentSpansSummary({
    Authorization: "Bearer sk_live_xxxxx",
    experiment_id: "experiment_id",
    start_time: "start_time",
    end_time: "end_time"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.GetExperimentSpansSummaryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ExperimentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.experiments.<a href="/src/api/resources/experiments/client/Client.ts">exportExperimentSpans</a>({ ...params }) -> core.Page&lt;Record&lt;string, unknown&gt;, Respan.ExportExperimentSpansResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Export all experiment spans. Supports pagination and sorting.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.experiments.exportExperimentSpans({
    Authorization: "Bearer sk_live_xxxxx",
    experiment_id: "experiment_id",
    "export": "export",
    page: 1,
    page_size: 1,
    sort_by: "sort_by",
    start_time: "start_time",
    end_time: "end_time"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.experiments.exportExperimentSpans({
    Authorization: "Bearer sk_live_xxxxx",
    experiment_id: "experiment_id",
    "export": "export",
    page: 1,
    page_size: 1,
    sort_by: "sort_by",
    start_time: "start_time",
    end_time: "end_time"
});
while (page.hasNextPage()) {
    page = page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ExportExperimentSpansRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ExperimentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Evaluators
<details><summary><code>client.evaluators.<a href="/src/api/resources/evaluators/client/Client.ts">createEvaluator</a>({ ...params }) -> Respan.CreateEvaluatorResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new evaluator for scoring LLM outputs. Specify `type` and `score_value_type`. Optionally use `eval_class` for pre-built templates.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluators.createEvaluator({
    Authorization: "Bearer sk_live_xxxxx",
    name: "Response Quality",
    type: "llm",
    score_value_type: "numerical"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateEvaluatorRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvaluatorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluators.<a href="/src/api/resources/evaluators/client/Client.ts">retrieveEvaluator</a>({ ...params }) -> Respan.RetrieveEvaluatorResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve an evaluator by ID, including its full configuration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluators.retrieveEvaluator({
    Authorization: "Bearer sk_live_xxxxx",
    evaluator_id: "evaluator_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveEvaluatorRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvaluatorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluators.<a href="/src/api/resources/evaluators/client/Client.ts">deleteEvaluator</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an evaluator.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluators.deleteEvaluator({
    Authorization: "Bearer sk_live_xxxxx",
    evaluator_id: "evaluator_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteEvaluatorRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvaluatorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluators.<a href="/src/api/resources/evaluators/client/Client.ts">updateEvaluator</a>({ ...params }) -> Respan.UpdateEvaluatorResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an evaluator's configuration, scoring, or automation settings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluators.updateEvaluator({
    Authorization: "Bearer sk_live_xxxxx",
    evaluator_id: "evaluator_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdateEvaluatorRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvaluatorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluators.<a href="/src/api/resources/evaluators/client/Client.ts">runEvaluator</a>({ ...params }) -> Respan.RunEvaluatorResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Run an evaluator against spans or a dataset to generate scores.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluators.runEvaluator({
    Authorization: "Bearer sk_live_xxxxx",
    evaluator_id: "evaluator_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RunEvaluatorRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvaluatorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluators.<a href="/src/api/resources/evaluators/client/Client.ts">listEvaluators</a>({ ...params }) -> Respan.ListEvaluatorsResponseItem[]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List evaluators with optional filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.evaluators.listEvaluators({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListEvaluatorsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvaluatorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Datasets
<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">retrieveDataset</a>({ ...params }) -> Respan.RetrieveDatasetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a dataset by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.retrieveDataset({
    Authorization: "Bearer sk_live_xxxxx",
    dataset_id: "dataset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveDatasetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">deleteDataset</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a dataset and all its spans.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.deleteDataset({
    Authorization: "Bearer sk_live_xxxxx",
    dataset_id: "dataset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteDatasetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">updateDataset</a>({ ...params }) -> Respan.UpdateDatasetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a dataset's name or description.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.updateDataset({
    Authorization: "Bearer sk_live_xxxxx",
    dataset_id: "dataset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdateDatasetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">createDataset</a>({ ...params }) -> Respan.CreateDatasetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new dataset, either empty or populated from existing spans using filters and sampling.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.createDataset({
    Authorization: "Bearer sk_live_xxxxx",
    name: "qa-test-set"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateDatasetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">listDatasets</a>({ ...params }) -> Respan.ListDatasetsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List datasets with pagination and filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.listDatasets({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListDatasetsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">listspanswithfilters</a>({ ...params }) -> Respan.DatasetsListSpansWithFiltersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List spans in a dataset with filters and pagination. See [Filters API Reference](/docs/api-reference/reference/filters-api-reference).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.listspanswithfilters({
    Authorization: "Bearer sk_live_xxxxx",
    dataset_id: "dataset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DatasetsListSpansWithFiltersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">createDatasetSpan</a>({ ...params }) -> Respan.CreateDatasetSpanResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new span in a dataset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.createDatasetSpan({
    Authorization: "Bearer sk_live_xxxxx",
    dataset_id: "dataset_id",
    input: "What is 2+2?",
    output: "4"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateDatasetSpanRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">retrievespan</a>({ ...params }) -> Respan.DatasetsRetrieveSpanResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a single span from a dataset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.retrievespan({
    Authorization: "Bearer sk_live_xxxxx",
    dataset_id: "dataset_id",
    log_id: "log_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DatasetsRetrieveSpanRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">deleteSpan</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a single span from a dataset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.deleteSpan({
    Authorization: "Bearer sk_live_xxxxx",
    dataset_id: "dataset_id",
    log_id: "log_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteSpanRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">updateSpanPartial</a>({ ...params }) -> Respan.UpdateSpanPartialResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update fields on a span in a dataset. Only provided fields are updated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.updateSpanPartial({
    Authorization: "Bearer sk_live_xxxxx",
    dataset_id: "dataset_id",
    log_id: "log_id",
    body: {
        "key": "value"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdateSpanPartialRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">deleteSpans</a>({ ...params }) -> Respan.DeleteSpansResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete spans from a dataset by filters, or delete all spans.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.deleteSpans({
    Authorization: "Bearer sk_live_xxxxx",
    dataset_id: "dataset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteSpansRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">addSpansToDataset</a>({ ...params }) -> Respan.AddSpansToDatasetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Add existing spans to a dataset by their IDs.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.addSpansToDataset({
    Authorization: "Bearer sk_live_xxxxx",
    dataset_id: "dataset_id",
    log_ids: ["log_abc", "log_def"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.AddSpansToDatasetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">runEvalOnDataset</a>({ ...params }) -> Respan.RunEvalOnDatasetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Run evaluators on all spans in a dataset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.runEvalOnDataset({
    Authorization: "Bearer sk_live_xxxxx",
    dataset_id: "dataset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RunEvalOnDatasetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">listEvalRuns</a>({ ...params }) -> Respan.ListEvalRunsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List evaluation runs for a dataset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.datasets.listEvalRuns({
    Authorization: "Bearer sk_live_xxxxx",
    dataset_id: "dataset_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListEvalRunsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Scores
<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">listScores</a>({ ...params }) -> Respan.ListScoresResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all evaluation scores with pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scores.listScores({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListScoresRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">createScore</a>({ ...params }) -> Respan.CreateScoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new evaluation score.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scores.createScore({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateScoreRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">retrieveScore</a>({ ...params }) -> Respan.RetrieveScoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific score by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scores.retrieveScore({
    Authorization: "Bearer sk_live_xxxxx",
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveScoreRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">deleteScore</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an evaluation score.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scores.deleteScore({
    Authorization: "Bearer sk_live_xxxxx",
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteScoreRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">updateScore</a>({ ...params }) -> Respan.UpdateScoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an existing score. Only provided fields are updated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scores.updateScore({
    Authorization: "Bearer sk_live_xxxxx",
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdateScoreRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">listSpanScores</a>({ ...params }) -> Respan.ListSpanScoresResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all scores for a specific span. Scores are automatically enriched with evaluator names when retrieving span details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scores.listSpanScores({
    Authorization: "Bearer sk_live_xxxxx",
    log_id: "log_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListSpanScoresRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">logScoresCreateSpanScore</a>({ ...params }) -> Respan.LogScoresCreateSpanScoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a score for a specific span. Only one score per evaluator per span is allowed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scores.logScoresCreateSpanScore({
    Authorization: "Bearer sk_live_xxxxx",
    log_id: "log_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.LogScoresCreateSpanScoreRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">retrieveSpanScore</a>({ ...params }) -> Respan.RetrieveSpanScoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific score for a span.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scores.retrieveSpanScore({
    Authorization: "Bearer sk_live_xxxxx",
    log_id: "log_id",
    score_id: "score_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveSpanScoreRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">deleteSpanScore</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a score from a span.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scores.deleteSpanScore({
    Authorization: "Bearer sk_live_xxxxx",
    log_id: "log_id",
    score_id: "score_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteSpanScoreRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">updateSpanScore</a>({ ...params }) -> Respan.UpdateSpanScoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a score for a specific span. Only provided fields are updated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.scores.updateSpanScore({
    Authorization: "Bearer sk_live_xxxxx",
    log_id: "log_id",
    score_id: "score_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdateSpanScoreRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Models
<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">listModels</a>({ ...params }) -> Respan.ListModelsResponseItem[]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all available models including pricing, context window, and provider info.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.listModels({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListModelsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">listCustomModels</a>({ ...params }) -> Respan.ListCustomModelsResponseItem[]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all models accessible to your organization, including global models and custom models.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.listCustomModels({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListCustomModelsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">createCustomModel</a>({ ...params }) -> Respan.CreateCustomModelResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new custom model or update an existing one (upsert by `model_name`). Custom models allow organization-specific configurations with custom pricing, capabilities, and provider associations.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.createCustomModel({
    Authorization: "Bearer sk_live_xxxxx",
    model_name: "my-custom-gpt-4"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateCustomModelRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">retrieveCustomModel</a>({ ...params }) -> Respan.RetrieveCustomModelResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a model by name. Global models are accessible by anyone. Custom models are only accessible by the owning organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.retrieveCustomModel({
    Authorization: "Bearer sk_live_xxxxx",
    model_name: "model_name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveCustomModelRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">deleteCustomModel</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a custom model. Only custom models (`source: "db"`) can be deleted. This action is permanent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.deleteCustomModel({
    Authorization: "Bearer sk_live_xxxxx",
    model_name: "model_name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteCustomModelRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">updateCustomModel</a>({ ...params }) -> Respan.UpdateCustomModelResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a custom model. Only provided fields are updated. The `model_name` field is read-only. Only the owning organization can update their custom models.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.updateCustomModel({
    Authorization: "Bearer sk_live_xxxxx",
    model_name: "model_name"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdateCustomModelRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">listCustomProviders</a>({ ...params }) -> Respan.ListCustomProvidersResponseItem[]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all custom providers. The `api_key` and `extra_kwargs` fields are write-only and never returned for security.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.listCustomProviders({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListCustomProvidersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">createCustomProvider</a>({ ...params }) -> Respan.CreateCustomProviderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new custom provider or update an existing one (upsert by `provider_id`). The `api_key` and `extra_kwargs` fields are write-only and never returned for security.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.createCustomProvider({
    Authorization: "Bearer sk_live_xxxxx",
    provider_id: "my-azure-provider",
    provider_name: "My Azure Provider"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateCustomProviderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">retrieveCustomProvider</a>({ ...params }) -> Respan.RetrieveCustomProviderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a custom provider by ID. Sensitive fields (`api_key`, `extra_kwargs`) are never returned. The `api_key` and `extra_kwargs` fields are write-only and never returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.retrieveCustomProvider({
    Authorization: "Bearer sk_live_xxxxx",
    provider_id: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveCustomProviderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">deleteCustomProvider</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a custom provider. Managed providers cannot be deleted. Deleting a provider may affect models that reference it. This action is permanent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.deleteCustomProvider({
    Authorization: "Bearer sk_live_xxxxx",
    provider_id: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteCustomProviderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">updateCustomProvider</a>({ ...params }) -> Respan.UpdateCustomProviderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a custom provider. Only provided fields are updated. The `provider_id` is read-only. Managed providers cannot have critical fields modified.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.models.updateCustomProvider({
    Authorization: "Bearer sk_live_xxxxx",
    provider_id: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdateCustomProviderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Temporary API Keys
<details><summary><code>client.temporaryApiKeys.<a href="/src/api/resources/temporaryApiKeys/client/Client.ts">listApiKeys</a>({ ...params }) -> Respan.ListApiKeysResponseItem[]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all API keys for your organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.temporaryApiKeys.listApiKeys({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListApiKeysRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TemporaryApiKeysClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.temporaryApiKeys.<a href="/src/api/resources/temporaryApiKeys/client/Client.ts">createApiKey</a>({ ...params }) -> Respan.CreateApiKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.temporaryApiKeys.createApiKey({
    Authorization: "Bearer sk_live_xxxxx"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateApiKeyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TemporaryApiKeysClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.temporaryApiKeys.<a href="/src/api/resources/temporaryApiKeys/client/Client.ts">retrieveApiKey</a>({ ...params }) -> Respan.RetrieveApiKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve an API key by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.temporaryApiKeys.retrieveApiKey({
    Authorization: "Bearer sk_live_xxxxx",
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.RetrieveApiKeyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TemporaryApiKeysClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.temporaryApiKeys.<a href="/src/api/resources/temporaryApiKeys/client/Client.ts">deleteApiKey</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an API key. This action is irreversible.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.temporaryApiKeys.deleteApiKey({
    Authorization: "Bearer sk_live_xxxxx",
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.DeleteApiKeyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TemporaryApiKeysClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.temporaryApiKeys.<a href="/src/api/resources/temporaryApiKeys/client/Client.ts">updateApiKey</a>({ ...params }) -> Respan.UpdateApiKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an API key's name, expiry, or test status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.temporaryApiKeys.updateApiKey({
    Authorization: "Bearer sk_live_xxxxx",
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdateApiKeyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TemporaryApiKeysClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Credit Transactions
<details><summary><code>client.creditTransactions.<a href="/src/api/resources/creditTransactions/client/Client.ts">creditTransactionsList</a>({ ...params }) -> core.Page&lt;Respan.CreditTransactionsListResponse.Results.Item, Respan.CreditTransactionsListResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List credit transactions with pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.creditTransactions.creditTransactionsList({
    Authorization: "Bearer sk_live_xxxxx"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.creditTransactions.creditTransactionsList({
    Authorization: "Bearer sk_live_xxxxx"
});
while (page.hasNextPage()) {
    page = page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreditTransactionsListRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditTransactionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.creditTransactions.<a href="/src/api/resources/creditTransactions/client/Client.ts">creditTransactionsRetrieve</a>({ ...params }) -> Respan.CreditTransactionsRetrieveResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of a specific credit transaction.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.creditTransactions.creditTransactionsRetrieve({
    Authorization: "Bearer sk_live_xxxxx",
    id: "id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreditTransactionsRetrieveRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CreditTransactionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Automations
<details><summary><code>client.automations.<a href="/src/api/resources/automations/client/Client.ts">listConditions</a>({ ...params }) -> Respan.ListConditionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List automation conditions with pagination and filtering.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.automations.listConditions({
    Authorization: "Bearer sk_live_xxxxx",
    condition_type: "single_log"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.ListConditionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AutomationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.automations.<a href="/src/api/resources/automations/client/Client.ts">createCondition</a>({ ...params }) -> Respan.CreateConditionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create an automation condition that defines which spans should trigger evaluations.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.automations.createCondition({
    Authorization: "Bearer sk_live_xxxxx",
    name: "Successful Requests",
    condition_slug: "success_logs",
    condition_type: "single_log",
    condition_policy: {
        rules: [{
                field: "status_code",
                operator: "equals",
                value: 200
            }],
        connector: "AND"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateConditionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AutomationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.automations.<a href="/src/api/resources/automations/client/Client.ts">createAutomation</a>({ ...params }) -> Respan.CreateAutomationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create an online evaluation automation that automatically runs evaluators on spans matching specified conditions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.automations.createAutomation({
    Authorization: "Bearer sk_live_xxxxx",
    automation_slug: "prod_quality_monitor",
    name: "Production Quality Monitor",
    automation_type: "online_eval",
    condition: "cond-12345",
    evaluator_ids: ["eval-quality-uuid", "eval-safety-uuid"],
    configuration: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.CreateAutomationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AutomationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.automations.<a href="/src/api/resources/automations/client/Client.ts">updateAutomation</a>({ ...params }) -> Respan.UpdateAutomationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an automation. Use to enable/disable, change sampling rate, or update evaluator list. Only provided fields are updated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.automations.updateAutomation({
    Authorization: "Bearer sk_live_xxxxx",
    automation_id: "automation_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Respan.UpdateAutomationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AutomationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

