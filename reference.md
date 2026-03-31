# Reference
<details><summary><code>client.<a href="/src/Client.ts">textGeneration</a>({ ...params }) -> Respan.TextGenerationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Note>Make sure you add **Bearer** prefix to your token</Note>

You can paste the command below into your terminal to run your first API request. Make sure to replace `YOUR_RESPAN_API_KEY` with your actual Respan API key.

## Example Call


```bash cURL
curl -X POST "https://api.respan.ai/api/generate/" \
-H "Content-Type: application/json" \
-H "Authorization: Bearer {YOUR_RESPAN_API_KEY}" \
-d '{
  "messages": [
    {
      "role": "user",
      "content": "Hello"
    }
  ],
  "models": ["gpt-3.5-turbo", "gpt-3.5-turbo-16k"],
  "stream": false,
  "max_tokens": 100
}'
```

```python Python

def demo_call(input,
              model="claude-2" ,
              token="a4EUZEcl.RmrDVwbTI8yOFZNuKwSwYnrdCc03Qn6Z",
              stream=False
              ):
    headers = {
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {token}',
    }

    data = {
        'model': model,
        'messages': [{'role': 'user', 'content': input}],
        "stream": stream,
        "models": ["gpt-3.5-turbo", "gpt-3.5-turbo-16k"],
    }

    response = requests.post('https://api.respan.ai/api/generate/', headers=headers, json=data, stream=stream)
    return response

messages = "Say 'Hello World'"
print(demo_call(messages).json())
```

```TypeScript TypeScript
// Define the function with TypeScript
fetch('https://api.respan.ai/api/generate/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer a4EUZEcl.RmrDVwbTI8yOFZNuKwSwYnrdCc03Qn6Z'
  }
    body: JSON.stringify({
        models: ['gpt-3.5-turbo', 'gpt-3.5-turbo-16k'],
        messages: [{role: 'user', content: "Say 'Hello World'"}]
    })
})
.then(response => response.json())
.then(data => console.log(data));
```


## OpenAI Parameters


- `model` *string*: Specify which model to use. See the list of model
  [here](/integrations/overview/overview)


- `messages` *array* **required**: List of messages to send to the endpoint in the [OpenAI style](https://platform.openai.com/docs/api-reference/chat/create#chat-create-messages), each of them following this format:
  ```json
  {
    "role": "user", // Available choices are user, system or assistant
    "content": "Hello?"
  }
  ```

  <strong>Image Processing</strong> If you want to use the image processing feature, you need to use the following format to upload the image
  ```json
{
  "role": "user",
  "content": [
    {
        "type": "text",
        "text": "What’s in this image?"
    },
    {
        "type": "image_url",
        "image_url": {
        "url": "https://as1.ftcdn.net/v2/jpg/01/34/53/74/1000_F_134537443_VendrqyXIWyHrZgxdIsfyKUost734JDP.jpg"
        }
    }
  ]
}
  ```


- `max_tokens` *number*: Maximum number of tokens to generate in the response


- `temperature` *number*: Controls randomness in the output in the range of 0-2, higher temperature will
  a more random response.


- `n` *number*: Specify many completion choices to generate for each prompt.

  <strong>Caveat!</strong> While this can help improve generation quality by picking the optimal choice, this could also lead to more token usage.


- `stream` *boolean*: Whether to stream back partial progress token by token


{/* Add this to the concept page * /}


- `logprobs` *boolean*: Include the log probabilities on each token being selected.


- `echo` *boolean*: Echo back the prompt in addition to the completion


{/* Add this to the concept page * /}


- `stop` *array[string]*: Stop sequence


{/* Add this to the concept page * /}


- `presence_penalty` *number*: Specify how much to penalize new tokens based on whether they appear in the
  text so far. Increases the model's likelihood of talking about new topics


{/* Add this to the concept page * /}


- `frequency_penalty` *number*: Specify how much to penalize new tokens based on their existing frequency in
  the text so far. Decreases the model's likelihood of repeating the same line
  verbatim


{/* Add this to the concept page * /}


- `logit_bias` *dict*: Used to modify the probability of tokens appearing in the response


- `tools` *array[dict]*: A list of tools the model may call. Currently, only functions are supported as a tool. Use this to provide an array of functions the model may generate JSON inputs for.
  ```json
  {
      "type": "function",
      "function": {
        "name": "get_current_weather",
        "description": "Get the current weather in a given location",
        "parameters": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state, e.g. San Francisco, CA"
            },
            "unit": {
              "type": "string",
              "enum": ["celsius", "fahrenheit"]
            }
          },
          "required": ["location"]
        }
      }
    }
  ```


- `tool_choice` *dict*: Manually picking the choice of tool for the model to use. This will force the model to make a function call every time a function is passed in.
  ```json
  {
    "type": "function",
    "function": {"name": "name_of_the_function"},
  }
  ```


## Respan Parameters


- `request_breakdown` *boolean*: Adding this returns the summarization of the response in the response body. If streaming is on, the metrics will be streamed as the last chunk

<strong>Regular Response</strong>
```json
{
  "id": "chatcmpl-7476cf3f-fcc9-4902-a548-a12489856d8a",
  //... main part of the response body ...
  "request_breakdown": {
    "prompt_tokens": 6,
    "completion_tokens": 9,
    "cost": 4.8e-5,
    "prompt_messages": [
      {
        "role": "user",
        "content": "How are you doing today?"
      }
    ],
    "completion_message": {
      "content": " I'm doing well, thanks for asking!",
      "role": "assistant"
    },
    "model": "claude-2",
    "cached": false,
    "timestamp": "2024-02-20T01:23:39.329729Z",
    "status_code": 200,
    "stream": false,
    "latency": 1.8415491580963135,
    "scores": {},
    "category": "Questions",
    "metadata": {},
    "routing_time": 0.18612787732854486,
    "full_request": {
      "messages": [
        {
          "role": "user",
          "content": "How are you doing today?"
        }
      ],
      "model": "claude-2",
      "logprobs": true
    },
    "sentiment_score": 0
  }
}
```

<strong>Streaming Response</strong>

```json
//... other chunks ...
// The following is the last chunk
{
  "id": "request_breakdown",
  "choices": [
    {
      "delta": { "content": null, "role": "assistant" },
      "finish_reason": "stop",
      "request_breakdown": {
        "prompt_tokens": 6,
        "completion_tokens": 9,
        "cost": 4.8e-5, //  In usd
        "prompt_messages": [
          {
            "role": "user",
            "content": "How are you doing today?"
          }
        ],
        "completion_message": {
          "content": " I'm doing well, thanks for asking!",
          "role": "assistant"
        },
        "model": "claude-2",
        "cached": false,
        "timestamp": "2024-02-20T01:23:39.329729Z",
        "status_code": 200,
        "stream": false,
        "latency": 1.8415491580963135, // in seconds
        "scores": {},
        "category": "Questions",
        "metadata": {},
        "routing_time": 0.18612787732854486, // in seconds
        "full_request": {
          "messages": [
            {
              "role": "user",
              "content": "How are you doing today?"
            }
          ],
          "model": "claude-2",
          "logprobs": true
        },
        "sentiment_score": 0
      },
      "index": 0,
      "message": { "content": null, "role": "assistant" }
    }
  ],
  "created": 1706100589,
  "model": "extra_parameter",
  "object": "chat.completion.chunk",
  "system_fingerprint": null,
  "usage": {}
}
```


- `models` *array*: Specify the list of models for the router to choose between. If not specified,{" "}
  <strong>all models</strong> will be used. See the list of models
  [here](/integrations/overview/overview)

  If only one model is specified, it will be treated as if `model` parameter is used and the router will not trigger.


- `fallback_models` *array*: Specify the list of backup models (ranked by priority) to respond in case of a
  failure in the primary model. See the list of models
  [here](/integrations/overview/overview)


- `customer_credentials` *object*: You can pass in a dictionary of your customer's credentials and deployment variables for [supported providers](/integrations/overview/overview) and use their credits when the router is calling models from those providers.
```json
{
  "openai": {
    "api_key": "sk-DEacrWTDndFYhdcLYKF6T3BlbkdfghuyTj4sYL2v1EDhg3iz5",
    "some_vars": "some_values"
  },
  "provider_id": {
    "some_provider_var_names": "some_provider_var_values"
  }
}
```


- `customer_identifier` *string*: Use this as a tag to identify the user associated with the API call.


- `metadata` *dict*: You can add any key-value pair to this metadata field for your reference, contact team@respan.ai if you need extra parameter support for your use case.

Example:

```json
{
  "my_value_key": "my_value"
}
```


- `disable_log` *boolean*: When set to true, only the request and the [performance
  metrics](/documentation/features/monitoring/metrics) will be recorded, input
  and output messages will be omitted from the log.


- `exclude_models` *array*: The list of models to exclude from the router's selection. See the list of models [here](/integrations/overview/overview)

  This only excludes models in the router, if `model` parameter will take precedence over this parameter, and`fallback_models` and [safety net](/documentation/features/monitoring/notifications/subscribe-alerts) will still use the excluded models to catch failures.


- `exclude_providers` *array*: The list of providers to exclude from the router's selection. All models under the provider will be excluded. See the list of providers [here](/integrations/overview/overview)

  This only excludes models in the router, if `model` parameter will take precedence over this parameter, and`fallback_models` and [safety net](/documentation/features/monitoring/notifications/subscribe-alerts) will still use the excluded models to catch failures.


## Deprecated Parameters


- `customer_api_keys` *object*: You can pass in a dictionary of your customer's API keys for specific models. If the router selects a model that is in the dictionary, it will attempt to use the customer's API key for calling the model before using your [integration API key](/documentation/admin/llm-provider-keys) or Respan's default API key.

```json
{
  "gpt-3.5-turbo": "your_customer_api_key",
  "gpt-4": "your_customer_api_key",
}
```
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
await client.textGeneration({
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RespanClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Health
<details><summary><code>client.health.<a href="/src/api/resources/health/client/Client.ts">check</a>() -> Respan.HealthCheckResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Check the health status of the Respan API. Returns the current server status and API version. This endpoint does not require authentication.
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
await client.health.check();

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

**requestOptions:** `HealthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Logs
<details><summary><code>client.logs.<a href="/src/api/resources/logs/client/Client.ts">createSpan</a>({ ...params }) -> Respan.CreateSpanResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This guide shows you how to create any type of LLM span in Respan using the **universal input/output design** that supports all span types.

<Warning>
**Span size limit: 20MB**

Each span payload has a maximum size limit of 20MB. This includes the `input`, `output`, and all other fields combined. Spans exceeding this limit will be rejected.
</Warning>

## Input/Output

**Respan uses universal `input` and `output` fields across all span types.** 

- **Chat completions**: Messages arrays
- **Embeddings**: Text strings or arrays
- **Transcriptions**: Audio metadata → text
- **Speech**: Text → audio
- **Workflows/Tasks**: Any custom data structure
- **Agent operations**: Complex nested objects

**How it works:**
1. You provide `input` and `output` fields in any structure (string, object, array, etc.)
2. Set `log_type` to indicate span type (`"chat"`, `"embedding"`, `"workflow"`, etc.)
3. Respan automatically extracts type-specific fields for backward compatibility
4. Your data is stored efficiently and retrieved with both universal and type-specific fields

For complete `log_type` specifications, see [log types](/documentation/resources/reference/data-model#log-types).

<Note>
### Legacy field support

For backward compatibility, Respan still supports legacy fields:


- `prompt_messages` *array*: **Legacy field.** Use `input` instead.


- `completion_message` *object*: **Legacy field.** Use `output` instead.

</Note>


## Request body

### Core fields


- `input` *string | object | array*: Universal input field for the span. Structure depends on `log_type`:
- **Chat**: JSON string of messages array or messages array directly
- **Embedding**: Text string or array of strings
- **Workflow/Task**: Any JSON-serializable structure
- **Transcription**: Audio file reference or metadata object
- **Speech**: Text string or TTS configuration object

See the **Span Types** section below for complete specifications.


**Example for Chat**

```json
"input": "[{\"role\":\"system\",\"content\":\"You are helpful.\"},{\"role\":\"user\",\"content\":\"Hello\"}]"
```


**Example for Embedding**

```json
"input": "Respan is an LLM observability platform"
```


**Example for Workflow**

```json
"input": "{\"query\":\"Help with order #12345\",\"context\":{\"user_id\":\"123\"}}"
```


- `output` *string | object | array*: Universal output field for the span. Structure depends on `log_type`:
- **Chat**: JSON string of completion message or message object directly
- **Embedding**: Array of vector embeddings
- **Workflow/Task**: Any JSON-serializable result structure
- **Transcription**: Transcribed text string
- **Speech**: Audio file reference or base64 audio data


**Example for Chat**

```json
"output": "{\"role\":\"assistant\",\"content\":\"Hello! How can I help you?\"}"
```


**Example for Embedding**

```json
"output": "[0.123, -0.456, 0.789, ...]"
```


- `log_type` *string*: Type of span being logged. Determines how `input` and `output` are parsed.

**Supported types:**
- `"chat"` - Chat completion requests (default)
- `"completion"` - Legacy completion requests
- `"response"` - OpenAI Response API
- `"embedding"` - Embedding generation
- `"transcription"` - Speech-to-text
- `"speech"` - Text-to-speech
- `"workflow"` or `"agent"` - Workflow/agent execution
- `"task"` or `"tool"` - Task/tool execution
- `"function"` - Function call
- `"generation"` - Generation span
- `"handoff"` - Agent handoff
- `"guardrail"` - Safety check
- `"custom"` - Custom span type


**Default Behavior**

If not specified, defaults to `"chat"`. For chat types, the system automatically extracts `prompt_messages` and `completion_message` from `input` and `output` for backward compatibility.

For complete specifications of each type, see [log types](/documentation/resources/reference/data-model#log-types).


- `model` *string*: The model used for the inference. Optional but recommended for chat/completion/embedding types.


**Example**

```json
"model": "gpt-4o-mini"
```


### Telemetry

Performance metrics and cost tracking for monitoring LLM efficiency.


- `usage` *object*: Token usage information for the request.


**Properties**


- `prompt_tokens` *integer*: Number of tokens in the prompt/input.


- `completion_tokens` *integer*: Number of tokens in the completion/output.


- `total_tokens` *integer*: Total tokens (prompt + completion).


- `prompt_tokens_details` *object*: Detailed breakdown of prompt tokens (e.g., cached tokens).


- `cache_creation_prompt_tokens` *integer*: For Anthropic models: tokens used to create the cache.


**Example**

```json
{
  "usage": {
    "prompt_tokens": 150,
    "completion_tokens": 85,
    "total_tokens": 235,
    "prompt_tokens_details": {
      "cached_tokens": 10
    }
  }
}
```


- `cost` *float*: Cost of the inference in US dollars. If not provided, will be calculated automatically based on model pricing.


- `latency` *float*: Total request latency in seconds (replaces deprecated `generation_time`).

<Note>
Previously called `generation_time`. For backward compatibility, both field names are supported.
</Note>


- `time_to_first_token` *float*: Time to first token (TTFT) in seconds. Useful for streaming responses and voice AI applications.

<Note>
Previously called `ttft`. Both field names are supported.
</Note>


- `tokens_per_second` *float*: Generation speed in tokens per second.


### Metadata

Custom tracking and identification parameters for advanced analytics and filtering.


- `metadata` *object*: You can add any key-value pair to this metadata field for your reference. Useful for custom analytics and filtering.


**Example**

```json
{
  "metadata": {
    "language": "en",
    "environment": "production",
    "version": "v1.0.0",
    "feature": "chat_support",
    "user_tier": "premium"
  }
}
```


- `customer_identifier` *string*: An identifier for the customer that invoked this request. Helps with visualizing user activities. See [customer identifier details](/documentation/features/user-analytics/customer-identifier).


**Example**

```json
"customer_identifier": "user_123"
```


- `customer_params` *object*: Extended customer information (alternative to individual customer fields).


**Properties**


- `customer_identifier` *string*: Customer identifier.


- `name` *string*: Customer name.


- `email` *string*: Customer email.


**Example**

```json
{
  "customer_params": {
    "customer_identifier": "customer_123",
    "name": "John Doe",
    "email": "john.doe@example.com"
  }
}
```


- `thread_identifier` *string*: A unique identifier for the conversation thread. Useful for multi-turn conversations.


- `custom_identifier` *string*: Same functionality as `metadata`, but indexed for faster querying.


**Example**

```json
"custom_identifier": "ticket_12345"
```


- `group_identifier` *string*: Group identifier. Use to group related spans together.


### Workflow & tracing

Parameters for distributed tracing and workflow tracking.


- `trace_unique_id` *string*: Unique identifier for the trace. Used to link multiple spans together in distributed tracing.


- `span_workflow_name` *string*: Name of the workflow this span belongs to.


- `span_name` *string*: Name of this specific span/task within the workflow.


- `span_parent_id` *string*: ID of the parent span. Used to build the trace hierarchy.


## Advanced parameters

### Tool calls and function calling


- `tools` *array*: A list of tools the model may call. Currently, only functions are supported as a tool.


**Properties**


- `type` *string* **required**: The type of the tool. Currently, only `function` is supported.


- `function` *object* **required**: **Properties**


- `name` *string* **required**: The name of the function.


- `description` *string*: A description of what the function does.


- `parameters` *object*: The parameters the function accepts.


**Example**

```json
"tools": [
    {
        "type": "function",
        "function": {
            "name": "get_current_weather",
            "description": "Get the current weather in a given location",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "The city and state, e.g. San Francisco, CA"
                    },
                    "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
                },
                "required": ["location"]
            }
        }
    }
]
```


- `tool_choice` *string | object*: Controls which (if any) tool is called by the model. Can be `"none"`, `"auto"`, or an object specifying a specific tool.


**Example**

```json
"tool_choice": {
    "type": "function",
    "function": {
        "name": "get_current_weather"
    }
}
```


### Response configuration


- `response_format` *object*: Setting to `{ "type": "json_schema", "json_schema": {...} }` enables Structured Outputs.


**Possible types**

- **Text**: `{ "type": "text" }` - Default response format
- **JSON Schema**: `{ "type": "json_schema", "json_schema": {...} }` - Structured outputs
- **JSON Object**: `{ "type": "json_object" }` - Legacy JSON format


### Model configuration


- `temperature` *number*: Controls randomness in the output (0-2). Higher values produce more random responses.


- `top_p` *number*: Nucleus sampling parameter. Alternative to temperature.


- `frequency_penalty` *number*: Penalizes tokens based on their frequency in the text so far.


- `presence_penalty` *number*: Penalizes tokens based on whether they appear in the text so far.


- `max_tokens` *integer*: Maximum number of tokens to generate.


- `stop` *array[string]*: Stop sequences where generation will stop.


### Error handling and status


- `status_code` *integer*: The HTTP status code for the request. Default is 200 (success).


**Supported status codes**

All valid HTTP status codes are supported: `200`, `201`, `400`, `401`, `403`, `404`, `429`, `500`, `502`, `503`, `504`, etc.


- `error_message` *string*: Error message if the request failed. Default is empty string.


- `warnings` *string | object*: Any warnings that occurred during the request.


- `status` *string*: Request status. Common values: `"success"`, `"error"`.


### Additional configuration


- `stream` *boolean*: Whether the response was streamed.


- `prompt_id` *string*: ID of the prompt template used. See [Prompts documentation](/documentation/features/prompt-management/manage-prompts).


- `prompt_name` *string*: Name of the prompt template.


- `is_custom_prompt` *boolean*: Whether the prompt is a custom prompt. Set to `true` if using custom `prompt_id`.


- `timestamp` *string*: ISO 8601 timestamp when the request completed.


**Example**

```json
"timestamp": "2025-01-01T10:30:00Z"
```


- `start_time` *string*: ISO 8601 timestamp when the request started.


- `full_request` *object*: The full request object. Useful for logging additional configuration parameters.

<Note>
Tool calls and other nested objects will be automatically extracted from `full_request`.
</Note>


- `full_response` *object*: The full response object from the model provider.


### Pricing configuration


- `prompt_unit_price` *number*: Custom price per 1M prompt tokens. Used for self-hosted or fine-tuned models.


**Example**

```json
"prompt_unit_price": 0.0042  // $0.0042 per 1M tokens
```


- `completion_unit_price` *number*: Custom price per 1M completion tokens. Used for self-hosted or fine-tuned models.


**Example**

```json
"completion_unit_price": 0.0042  // $0.0042 per 1M tokens
```


### API controls


- `respan_api_controls` *object*: Control the behavior of the Respan logging API.


**Properties**


- `block` *boolean*: If `false`, the server immediately returns initialization status without waiting for log completion.


**Example**

```json
{
  "respan_api_controls": {
    "block": true
  }
}
```


- `positive_feedback` *boolean*: Whether the user liked the output. `true` means positive feedback.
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
await client.logs.createSpan();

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

**requestOptions:** `LogsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.logs.<a href="/src/api/resources/logs/client/Client.ts">listSpans</a>({ ...params }) -> core.Page&lt;Record&lt;string, unknown&gt;, Respan.ListSpansResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The Spans List endpoint allows you to retrieve past spans with specified filters.

## Response fields

Each log in the response includes:

### Universal fields (All Span Types)
- **`input`** (string): JSON-serialized representation of the span's input data
- **`output`** (string): JSON-serialized representation of the span's output data
- **`log_type`** (string): Type of span (`"chat"`, `"embedding"`, `"workflow"`, etc.)

### Evaluation Scores
- **`scores`** (object): Map of evaluator scores `{ evaluator_id: score_data }`
  - Each evaluator's score includes:
    - **`evaluator_name`** (string): Name of the evaluator
    - **`evaluator_slug`** (string): Slug identifier for the evaluator
    - **`score_value`** (float): Numerical or boolean score value (booleans represented as 0.0 or 1.0)

<Note>
### Legacy compatibility
For `log_type="chat"`, `"completion"`, `"text"`, or `"response"`:
- **`prompt_messages`** (array): Full input messages array (extracted from `input`)
- **`completion_message`** (object): Full output message object (extracted from `output`)

For other span types (embedding, workflow, etc.), type-specific fields are extracted based on the `log_type`. See [log types](/documentation/resources/reference/data-model#log-types) for details.
</Note>


## Query parameters
You can add these parameters to the **URL query string**.
For example:
```
"https://api.respan.ai/api/request-logs/list/?page=1&sort_by=-id&is_test=false&all_envs=false&fetch_filters=false&page_size=1"
```

- `start_time` *string* **required**: The start time for filtering spans in ISO 8601 format. If not provided, defaults to 1 hour ago.
  
**Example**

```json
    {
      "start_time": "2025-08-15T00:00:00" // ISO 8601 format
    }
    ```


- `end_time` *string* **required**: The end time for filtering spans in ISO 8601 format. If not provided, defaults to current time.
  
**Example**

```json
    {
      "end_time": "2025-08-16T00:00:00" // ISO 8601 format
    }
    ```


- `sort_by` *string* **required**: The field to sort by. Default is `-id` (same as sort by `-timestamp`, but with better performance).
  `-` is for descending order, if not provided, it will be in ascending order.
  
    
**Properties**


- `id` *string*: Sort by the ID of each request.

        
- `cost` *string*: Sort by the cost of each request.

        
- `time_to_first_token` *string*: TTFT - useful for Voice AI applications

        
- `latency` *string*: Generation time of each request.

        
- `prompt_tokens` *string*: Input / prompt tokens of each request.

        
- `completion_tokens` *string*: Output / completion tokens of each request.

        
- `all_tokens` *string*: Total tokens of each request.

        
" type="string">
          Sort by evaluator score. Use the evaluator's UUID as the suffix. Example: `scores__d4f46e95-73ff-4166-8581-928c1a1b1589`


    
**Example**

```json
    {
      "sort_by": "cost" //sort by cost in ascending order.
    }
    ```


- `all_envs` *string*: Whether to include spans from all environments. `is_test` parameter will override this parameter.
  Options: `true`, `false`.


- `is_test` *string*: Whether the span is a test call or not. This parameter will override the `all_envs` parameter.
  Options: `true`, `false`.


- `fetch_filters` *string*: Whether to retrieve the available filtering options. Enabling this could slow down the response time.
  Options: `true`, `false`.


- `page_size` *number*: The number of spans to return per page. Maximum is 1000.


- `page` *number*: The page number of the current spans.


- `include_fields` *string*: Comma separated fields to be included in the response spans. This parameter allows you to specify which fields should be returned to improve performance and reduce response size.
  <Note>
    include_fields guarantees the listed fields will be present in each span item, but it does not enforce exclusivity. The API may still return additional fields required for the endpoint (e.g., identifiers, pagination-related fields, or internal metadata).
  </Note>
  
**Example**

```
    include_fields=custom_identifier,customer_identifier,id,latency
    ```


## URL-based Filtering (Quick Filters)

You can filter spans directly via URL query parameters. This is useful for sharing filtered views, bookmarking, or building dynamic filter links.

### Basic Syntax

**Simple filtering:**
```
?<field>=<value>
```

**Advanced filtering with operators:**
```
?<field>[value]=<value>&<field>[operator]=<operator>&<field>[connector]=<connector>
```

### Parameters

- **`[value]`**: The filter value (required)
- **`[operator]`**: Comparison operator (optional, defaults to `""` for equality)
  - `""` (empty): Exact match (is)
  - `"not"`: Not equal (is not)
- **`[connector]`**: Logic connector (optional, defaults to `"AND"`)
  - `"AND"`: Combine with previous filter using AND
  - `"OR"`: Combine with previous filter using OR

### Field Auto-Detection

The system automatically detects how to handle each URL parameter:

1. **Pagination/Sort parameters**: Skipped (page, page_size, sort_by, etc.)
2. **Metadata fields starting with "metadata__"**: Filter custom metadata
3. **Known span fields**: Filter directly on that field
4. **Unknown fields**: Treated as custom metadata (auto-prefix "metadata__")

### Known span fields

These fields can be filtered directly without the `metadata__` prefix:

- **Identifiers**: `customer_identifier`, `custom_identifier`, `thread_identifier`, `prompt_id`, `unique_id`
- **Tracing**: `trace_unique_id`, `span_name`, `span_workflow_name`
- **Provider/Model**: `model`, `deployment_name`, `provider_id`
- **Status**: `status_code`, `status`, `error_message`
- **Config**: `environment`, `log_type`, `stream`, `temperature`, `max_tokens`
- **Metrics**: `cost`, `latency`, `tokens_per_second`, `time_to_first_token`, `prompt_tokens`, `completion_tokens`, `total_request_tokens`

### Map-type Fields (Double Underscore Prefix)

- **Custom metadata**: `metadata__<key>` - Filter on custom metadata properties
- **Evaluator scores**: `scores__<evaluator_id>` - Filter/sort by evaluation scores (see below)

### URL Filter Examples


  
**Filter by customer identifier**

```bash
    POST /api/request-logs/list/?customer_identifier=user_123
    ```


  
**Filter with operator (status code not equal to 200)**

```bash
    POST /api/request-logs/list/?status_code[value]=200&status_code[operator]=not
    ```


  
**Filter by custom metadata (auto-detected)**

```bash
    # This automatically becomes: metadata__event_id = "xxx"
    POST /api/request-logs/list/?event_id=xxx
    ```


  
**Explicit metadata filter**

```bash
    POST /api/request-logs/list/?metadata__user_type=premium
    ```


  
**Multiple filters with OR logic**

```bash
    # (status_code = 200) OR (metadata__priority != "low")
    POST /api/request-logs/list/?status_code[value]=200&status_code[connector]=OR&priority[value]=low&priority[operator]=not&priority[connector]=OR
    ```


  
**Mixed known and unknown fields**

```bash
    # customer_identifier = "abc" AND metadata__event_id = "xxx" AND model = "gpt-4"
    POST /api/request-logs/list/?customer_identifier=abc&event_id=xxx&model=gpt-4
    ```


### Combining Multiple Filters

Multiple URL filters can be combined. All filters are joined with AND logic by default, or you can use the `[connector]` parameter for OR logic.


**Example: Combined filters**

```bash
  # Filter by customer identifier AND status code
  curl -X GET "https://api.respan.ai/api/request-logs/list/?customer_identifier=user_123&status_code=200&page_size=10" \
    -H "Authorization: Bearer YOUR_API_KEY"
  ```

  ```bash
  # Using operator syntax for advanced filtering
  curl -X GET "https://api.respan.ai/api/request-logs/list/?customer_identifier=user_123&cost[value]=0.01&cost[operator]=gte" \
    -H "Authorization: Bearer YOUR_API_KEY"
  ```


### Limitations

- Simple `?field=value` syntax supports only equality (`""`) and not-equal (`"not"`) operators
- For complex operators (`gt`, `gte`, `lt`, `lte`, `contains`, etc.), use the bracket syntax: `?field[value]=X&field[operator]=gt`
- Each field can only have one value in URL (no arrays)
- All URL values are treated as strings

## Sorting and Filtering by Evaluation Scores

You can sort and filter spans by evaluator scores using the `scores__` prefix pattern (consistent with `metadata__` filtering).

### Sorting by Scores

```bash
# Sort by a specific evaluator (use evaluator_id from scores object)
?sort_by=-scores__abc-123-def-456  # Descending (highest scores first)
?sort_by=scores__abc-123-def-456   # Ascending (lowest scores first)
```

**How to find your evaluator_id:**
- The `evaluator_id` is the key in the `scores` object returned in span responses
- It's the same as the UUID of the evaluator in your organization
- Example: If your scores object has `"d4f46e95-73ff-4166-8581-928c1a1b1589": {...}`, use `sort_by=-scores__d4f46e95-73ff-4166-8581-928c1a1b1589`

### Filtering by Scores

Use POST body filters to filter spans by score values:


  
**Filter spans with score greater than 4.0**

```bash
    curl -X POST "https://api.respan.ai/api/request-logs/list/" \
      -H "Authorization: Bearer YOUR_API_KEY" \
      -H "Content-Type: application/json" \
      -d '{
        "filters": {
          "scores__abc-123-def-456": {
            "operator": "gt",
            "value": [4.0]
          }
        }
      }'
    ```


  
**Filter spans with score less than or equal to 2.0**

```bash
    curl -X POST "https://api.respan.ai/api/request-logs/list/" \
      -H "Authorization: Bearer YOUR_API_KEY" \
      -H "Content-Type: application/json" \
      -d '{
        "filters": {
          "scores__abc-123-def-456": {
            "operator": "lte",
            "value": [2.0]
          }
        }
      }'
    ```


**Supported operators for score filters:**
- `""` (empty): Equal to
- `"gt"`: Greater than
- `"gte"`: Greater than or equal
- `"lt"`: Less than
- `"lte"`: Less than or equal
- `"not"`: Not equal to

**Note:** Score filtering and sorting leverage ClickHouse Map type indexes for efficient queries on large datasets.

## Body parameters
You can add these parameters to the **request body**:
```python
url = "https://api.respan.ai/api/request-logs/list/"
headers = {
    "Authorization": f"Bearer {YOUR_RESPAN_API_KEY}",
}
data = {
    "filters":    {
      "cost": {
        "operator": "gt",
        "value": [0.01]
      },
    }
}
response = requests.post(url, headers=headers, json=data)
```


- `filters` *object*: The filters to be applied to the spans. For available options in the response body, use the `fetch_filters` parameter.

<Note>If you want to filter your custom properties, you should add `metadata__`+ your custom property name. For example, if you want to filter your custom property `my_custom_property`, you should add `metadata__my_custom_property` to the filters.</Note>

**Example**

```json
    {
      "name_of_metric": {
        "operator": "gt",
        "value": [100]
      },
    }
```


- `operator` *string* **required**: Default is "" (equal).
  
  <Note>
  For a complete list of filter operators and examples, see the [Filters API Reference](/api-reference/reference/filters-api-reference).
  </Note>
  
  
**Properties**


- ` ` *string*: Equal
            
**Example**

```json
            {
              "name_of_metric": {
                "operator": "", // equal
                "value": [100]
              },
            }
            ```

        
- `iexact` *string*: case insensitive equal

        
- `lt` *string*: Less than

        
- `lte` *string*: Less than or equal

        
- `gt` *string*: Greater than

        
- `gte` *string*: Greater than or equal

        
- `contains` *string*: Contains

        
- `endswith` *string*: Ends with

        
- `startswith` *string*: Starts with

        
- `in` *string*: Can be used in arrays or text

        
- `isnull` *string*: Check if the field is null

        
- `icontains` *string*: Case insensitive contains

        
- `not` *string*: Not equal


```python Python
url = "https://api.respan.ai/api/request-logs/list/?page=1&sort_by=-id&is_test=false&all_envs=false&fetch_filters=false&page_size=1"


from urllib.parse import urlencode
params = {
    "page": 1,
    "sort_by": "-id",
    "is_test": "false",
    "all_envs": "false",
    "fetch_filters": "false",
    "page_size": 1
}
url = f"https://api.respan.ai/api/request-logs/list/?{urlencode(params)}"
headers = {
    "Authorization": f"Bearer {YOUR_RESPAN_API_KEY}",
}
data = {
    "filters": {}
}
response = requests.post(url, headers=headers, json=data)
```

```typescript TypeScript
const url = 'https://api.respan.ai/api/request-logs/list/';

const params = new URLSearchParams({
    page: '1',
    sort_by: '-id',
    is_test: 'false',
    all_envs: 'false',
    fetch_filters: 'false',
    page_size: '1'
}).toString();

const fullUrl = `${url}?${params}`;

const headers = {
    'Authorization': `Bearer ${YOUR_RESPAN_API_KEY}`,
    'Content-Type': 'application/json'
};

const data = {
    filters: {}
};

fetch(fullUrl, {
    method: 'POST',
    headers: headers,
    body: JSON.stringify(data)
})
.then(response => response.json())
.then(data => {
    console.log(data);
})
```
```bash cURL
curl -X POST "https://api.respan.ai/api/request-logs/list/?page=1&sort_by=-id&is_test=false&all_envs=false&fetch_filters=false&page_size=1" \
-H "Authorization: Bearer YOUR_RESPAN_API_KEY" \
-H "Content-Type: application/json" \
-d '{"filters": {}}'

```

```bash cURL (with URL filters)
# Filter by customer identifier using URL parameter
curl -X GET "https://api.respan.ai/api/request-logs/list/?customer_identifier=user_123&page_size=10" \
-H "Authorization: Bearer YOUR_RESPAN_API_KEY"
```

```bash cURL (URL filters + POST body)
# Combine URL and POST body filters
curl -X POST "https://api.respan.ai/api/request-logs/list/?customer_identifier=user_123&event_id=xxx" \
-H "Authorization: Bearer YOUR_RESPAN_API_KEY" \
-H "Content-Type: application/json" \
-d '{
  "filters": {
    "cost": {
      "operator": "gte",
      "value": [0.01]
    }
  }
}'
```

```bash cURL (custom metadata via URL)
# Filter by custom metadata fields
curl -X GET "https://api.respan.ai/api/request-logs/list/?user_tier=premium&department=sales" \
-H "Authorization: Bearer YOUR_RESPAN_API_KEY"
```


```json
{
    "count": 1250,
    "next": "https://api.respan.ai/api/request-logs/list/?page=2",
    "previous": null,
    "results": [
       {
        "unique_id": "xxxxx",
        "organization_key__name": "Respan Default",
        "organization": "Respan",
        "user": "hendrix@respan.ai",
        "is_example": false,
        "status": "success",
        "log_type": "chat",
        
        // Universal fields (all span types)
        "input": "[{\"role\":\"system\",\"content\":\"You are a helpful assistant\"},{\"role\":\"user\",\"content\":\"What is Respan?\"}]",
        "output": "{\"role\":\"assistant\",\"content\":\"Respan is a unified DevOps platform for AI products.\"}",
        
        // Type-specific fields (extracted from input/output for chat types)
        "prompt_messages": [
                {
                    "role": "system",
                    "content": "You are a helpful assistant"
                },
                {
                    "role": "user",
                    "content": "What is Respan?"
                }
        ],
        "completion_message": {
                "role": "assistant",
                "content": "Respan is a unified DevOps platform for AI products."
        },
        
        // Telemetry
        "prompt_tokens": 452,
        "completion_tokens": 89,
        "cost": 0.0005869,
        "latency": 1.2114145755767822,
        "time_to_first_token": null,
        "tokens_per_second": 73.4,
        "routing_time": 0.0,
        
        // Model info
        "model": "gpt-3.5-turbo",
        "foundation_model": "gpt-3.5-turbo",
        "provider_id": "openai",
        
        // Function calling
        "tool_choice": null,
        "tools": null,
        "tool_calls": null,
        
        // Metadata
        "timestamp": "2024-06-24T21:33:06.601353Z",
        "metadata": {
            // any custom params you passed
        },
        "customer_identifier": "123456",
        "customer_email": "",
        "thread_identifier": null,
        "custom_identifier": null,
        "trace_unique_id": null,
        
        // Evaluation Scores
        "scores": {
            "evaluator-id-123": {
                "evaluator_name": "Response Quality",
                "evaluator_slug": "response_quality",
                "score_value": 4.5
            }
        },
        
        // Status
        "failed": false,
        "stream": false,
        "status_code": 200,
        "used_custom_credential": false
       }
    ]
}

```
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
const pageableResponse = await client.logs.listSpans({
    start_time: "start_time",
    end_time: "end_time",
    sort_by: "sort_by",
    operator: "operator"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.logs.listSpans({
    start_time: "start_time",
    end_time: "end_time",
    sort_by: "sort_by",
    operator: "operator"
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

**requestOptions:** `LogsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.logs.<a href="/src/api/resources/logs/client/Client.ts">getSpansSummary</a>({ ...params }) -> Respan.GetSpansSummaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The Spans Summary endpoint returns aggregated statistics for spans matching the given filters. This is useful for getting quick insights into your LLM usage without fetching all individual spans.

<Note>
Both `GET` and `POST` methods are supported. `POST` is recommended when using complex filters.
</Note>

## Query parameters

Same parameters as the [List spans endpoint](/api-reference/observe/logs/list-spans):


- `start_time` *string*: The start time for filtering spans in ISO 8601 format. If not provided, defaults to 1 hour ago.
  
**Example**

```json
    {
      "start_time": "2025-08-15T00:00:00Z"
    }
    ```


- `end_time` *string*: The end time for filtering spans in ISO 8601 format. If not provided, defaults to current time.
  
**Example**

```json
    {
      "end_time": "2025-08-16T00:00:00Z"
    }
    ```


- `all_envs` *string*: Whether to include spans from all environments. `is_test` parameter will override this parameter.
  Options: `true`, `false`.


- `is_test` *string*: Whether to include test spans only. This parameter will override the `all_envs` parameter.
  Options: `true`, `false`.


## Body parameters

You can add filter parameters to the request body (same as [List spans endpoint](/api-reference/observe/logs/list-spans)):


- `filters` *object*: The filters to be applied to the spans.

<Note>
If you want to filter your custom properties, add `metadata__` + your custom property name. For example, to filter `my_custom_property`, use `metadata__my_custom_property`.

For a complete list of filter operators and examples, see the [Filters API Reference](/api-reference/reference/filters-api-reference).
</Note>


**Example**

```json
    {
      "model": {
        "operator": "",
        "value": ["gpt-4o"]
      },
      "cost": {
        "operator": "gte",
        "value": [0.01]
      }
    }
  ```


## URL-based Filtering

Just like the List spans endpoint, you can use URL parameters for quick filtering:

```bash
# Filter summary by customer
GET /api/request-logs/summary/?customer_identifier=user_123

# Filter by custom metadata
GET /api/request-logs/summary/?user_tier=premium&department=sales
```

See the [List spans endpoint](/api-reference/observe/logs/list-spans#url-based-filtering-quick-filters) for complete URL filtering documentation.

## Response

All fields are returned at the top level (consistent with experiments API format):


  Total cost in USD for all filtered spans.


  Total tokens (prompt + completion) for all filtered spans.


  Total number of requests matching the filters.


  Aggregated score summaries grouped by evaluator_id. Each evaluator includes:

  
    
      UUID of the evaluator
    

    
      URL-friendly identifier for the evaluator
    

    
      Display name of the evaluator
    

    
      Type of score: `"numerical"`, `"percentage"`, or `"boolean"`
    

    
      Average score for numerical/percentage evaluators. `null` for boolean evaluators.
    

    
      Count of true values for boolean evaluators. `null` for numerical/percentage evaluators.
    

    
      Count of false values for boolean evaluators. `null` for numerical/percentage evaluators.
    
  


<Note>
**Score Type Behavior:**
- **Numerical/Percentage evaluators**: Only `avg_score` is populated
- **Boolean evaluators**: Only `true_count` and `false_count` are populated
- **Other types**: String, categorical, and JSON evaluators are not included in aggregations
</Note>


```python Python


url = "https://api.respan.ai/api/request-logs/summary/"
headers = {
    "Authorization": f"Bearer {YOUR_RESPAN_API_KEY}",
    "Content-Type": "application/json"
}
params = {
    "start_time": "2025-12-01T00:00:00Z",
    "end_time": "2025-12-31T23:59:59Z"
}
data = {
    "filters": {
        "model": {
            "operator": "",
            "value": ["gpt-4o"]
        }
    }
}

response = requests.post(url, headers=headers, params=params, json=data)
print(response.json())
```

```typescript TypeScript
const url = 'https://api.respan.ai/api/request-logs/summary/';

const params = new URLSearchParams({
    start_time: '2025-12-01T00:00:00Z',
    end_time: '2025-12-31T23:59:59Z'
});

const headers = {
    'Authorization': `Bearer ${YOUR_RESPAN_API_KEY}`,
    'Content-Type': 'application/json'
};

const data = {
    filters: {
        model: {
            operator: '',
            value: ['gpt-4o']
        }
    }
};

fetch(`${url}?${params}`, {
    method: 'POST',
    headers: headers,
    body: JSON.stringify(data)
})
.then(response => response.json())
.then(data => console.log(data));
```

```bash cURL
curl -X POST "https://api.respan.ai/api/request-logs/summary/?start_time=2025-12-01T00:00:00Z&end_time=2025-12-31T23:59:59Z" \
-H "Authorization: Bearer YOUR_RESPAN_API_KEY" \
-H "Content-Type: application/json" \
-d '{
  "filters": {
    "model": {
      "operator": "",
      "value": ["gpt-4o"]
    }
  }
}'
```

```bash cURL (GET with URL filters)
# Quick summary with URL filters
curl -X GET "https://api.respan.ai/api/request-logs/summary/?customer_identifier=user_123&start_time=2025-12-01T00:00:00Z" \
-H "Authorization: Bearer YOUR_RESPAN_API_KEY"
```


```json 200 OK
{
  "total_cost": 15.67,
  "total_tokens": 1250000,
  "number_of_requests": 8453,
  "scores": {
    "550e8400-e29b-41d4-a716-446655440000": {
      "evaluator_id": "550e8400-e29b-41d4-a716-446655440000",
      "evaluator_slug": "quality_v1",
      "evaluator_name": "Response Quality",
      "score_value_type": "numerical",
      "avg_score": 4.2,
      "true_count": null,
      "false_count": null
    },
    "661e9511-f3ab-52e5-b827-557766551111": {
      "evaluator_id": "661e9511-f3ab-52e5-b827-557766551111",
      "evaluator_slug": "accuracy_v1",
      "evaluator_name": "Factual Accuracy",
      "score_value_type": "boolean",
      "avg_score": null,
      "true_count": 150,
      "false_count": 10
    }
  }
}
```


## Use Cases


  
**Monitor monthly costs**

```python
    # Get total cost for the current month
    import requests
    from datetime import datetime
    
    start_of_month = datetime.now().replace(day=1, hour=0, minute=0, second=0).isoformat() + "Z"
    
    response = requests.get(
        "https://api.respan.ai/api/request-logs/summary/",
        headers={"Authorization": f"Bearer {YOUR_API_KEY}"},
        params={
            "start_time": start_of_month,
            "environment": "prod"
        }
    )
    
    data = response.json()
    print(f"Monthly cost: ${data['total_cost']:.2f}")
    print(f"Total requests: {data['number_of_requests']}")
    
    # Access score summaries
    if "scores" in data:
        for evaluator_id, score_data in data["scores"].items():
            print(f"{score_data['evaluator_name']}: avg={score_data.get('avg_score', 'N/A')}")
    ```


  
**Compare model costs**

```python
    # Compare costs between different models
    models = ["gpt-4o", "gpt-4o-mini", "claude-3-5-sonnet-20241022"]
    
    for model in models:
        response = requests.post(
            "https://api.respan.ai/api/request-logs/summary/",
            headers={"Authorization": f"Bearer {YOUR_API_KEY}"},
            json={
                "filters": {
                    "model": {
                        "operator": "",
                        "value": [model]
                    }
                }
            }
        )
        data = response.json()
        print(f"{model}: ${data['total_cost']:.2f}")
    ```


  
**Track customer usage**

```python
    # Get summary for a specific customer
    response = requests.get(
        "https://api.respan.ai/api/request-logs/summary/",
        headers={"Authorization": f"Bearer {YOUR_API_KEY}"},
        params={
            "customer_identifier": "customer_123",
            "start_time": "2025-12-01T00:00:00Z"
        }
    )
    
    data = response.json()
    print(f"Customer cost: ${data['total_cost']:.2f}")
    print(f"Customer requests: {data['number_of_requests']}")
    ```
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
await client.logs.getSpansSummary();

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

**requestOptions:** `LogsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.logs.<a href="/src/api/resources/logs/client/Client.ts">retrieveSpan</a>({ ...params }) -> Respan.RetrieveSpanResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The Get Span endpoint allows you to retrieve complete information about a specific span by its unique ID, including:
- Full input/output content (`input` and `output` fields)
- Type-specific fields extracted based on `log_type`
- Credit and budget check results (`limit_info`)
- Evaluation scores
- Complete request/response metadata

## Response fields

Each span in the response includes:

### Universal fields (All Span Types)
- **`input`** (string): JSON-serialized representation of the span's input data
- **`output`** (string): JSON-serialized representation of the span's output data
- **`log_type`** (string): Type of span (`"chat"`, `"embedding"`, `"workflow"`, etc.)


<Note>
### Legacy compatibility
For `log_type="chat"`, `"completion"`, `"text"`, or `"response"`:
- **`prompt_messages`** (array): Full input messages array (extracted from `input`)
- **`completion_message`** (object): Full output message object (extracted from `output`)

For other span types (embedding, workflow, etc.), type-specific fields are extracted based on the `log_type`. See [span types](/documentation/resources/reference/data-model#log-types) for details.
</Note>

<Note>
You should first get the span list, and based on the unique_id in the list, retrieve the specific span. Learn more about the [span list endpoint](/api-reference/observe/logs/list-spans).
</Note>

## Credit and Budget Information

Every span includes credit and budget check information in the `respan_params.limit_info` field (available in the detail endpoint only).

### What is `limit_info`?

When you make an LLM request, Respan checks:
1. **Organization Credits**: Your organization's remaining credit balance
2. **Customer Budgets**: Per-customer spending limits (if configured)

The `limit_info` object shows the results of these checks.

### Structure

```json
{
  "limit_info": {
    "is_allowed": true,
    "limits": [
      {
        "name": "org_credits",
        "current_value": 29.99,
        "new_value": 29.98,
        "limit_value": 0.0,
        "is_within_limit": true
      },
      {
        "name": "customer_budget",
        "current_value": 8.50,
        "new_value": 8.49,
        "limit_value": 10.0,
        "is_within_limit": true
      }
    ]
  }
}
```

### Fields Explained

- **`is_allowed`**: Whether the request was allowed to proceed (all limits passed)
- **`limits`**: Array of individual limit check results
  - **`name`**: Type of limit - `"org_credits"` or `"customer_budget"`
  - **`current_value`**: Balance before this request (USD)
  - **`new_value`**: Balance after this request (USD)
  - **`limit_value`**: Minimum required balance (USD)
  - **`is_within_limit`**: Whether this specific check passed

### Use Cases

- **Monitor spending**: Track credit usage per request
- **Debug rejections**: Understand why a request was blocked
- **Customer analytics**: Analyze per-customer spending patterns
- **Budget alerts**: Build custom alerts when approaching limits


  
**Example: Request Allowed**

```json
    {
      "is_allowed": true,
      "limits": [
        {
          "name": "org_credits",
          "current_value": 50.00,
          "new_value": 49.98,
          "limit_value": 0.0,
          "is_within_limit": true
        }
      ]
    }
    ```
    *Request succeeded. Organization had $50 in credits, now has $49.98 after this $0.02 request.*


  
**Example: Request Blocked**

```json
    {
      "is_allowed": false,
      "limits": [
        {
          "name": "customer_budget",
          "current_value": 9.99,
          "new_value": 9.99,
          "limit_value": 10.0,
          "is_within_limit": false
        }
      ]
    }
    ```
    *Request blocked. Customer has used $9.99 of their $10 budget, not enough for this request.*


## Path parameters


- `unique_id` *string* **required**: The unique ID of the log to get.


```python


url = "https://api.respan.ai/api/request-logs/{{unique_id}}/"

payload = ""
headers = {
  'Authorization': 'Bearer {{your_api_key}}'
}

response = requests.request("GET", url, headers=headers, data=payload)

print(response.text)
```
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
await client.logs.retrieveSpan({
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

**requestOptions:** `LogsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.logs.<a href="/src/api/resources/logs/client/Client.ts">patchLogSpan</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates mutable fields of a span. Currently supports pinning for infinite retention, feedback annotations, and metadata updates.

## Pin a span

Set `is_pinned` to `true` to prevent the span from being deleted by your organization's retention TTL policy. Pinned spans are preserved indefinitely.

```Python Python
import requests

url = "https://api.respan.ai/api/request-logs/{unique_id}/"
api_key = "YOUR_RESPAN_API_KEY"
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

# Pin a span
response = requests.patch(url, headers=headers, json={"is_pinned": True})
print(response.json())
```

```TypeScript TypeScript
fetch('https://api.respan.ai/api/request-logs/{unique_id}/', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
  },
  body: JSON.stringify({ is_pinned: true })
})
.then(response => response.json())
.then(data => console.log(data));
```

## Unpin a span

```bash
curl -X PATCH "https://api.respan.ai/api/request-logs/{unique_id}/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"is_pinned": false}'
```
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
await client.logs.patchLogSpan({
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

**requestOptions:** `LogsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.logs.<a href="/src/api/resources/logs/client/Client.ts">ingestSpansFromTraces</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Ingest trace data as spans. This endpoint allows you to convert trace data into span format for storage and analysis using the **universal input/output design**.

## Universal input/output support

This endpoint accepts spans with:
- **`input`**: Any JSON-serializable structure (string, object, array)
- **`output`**: Any JSON-serializable structure (string, object, array)
- **`log_type`**: Determines how input/output are interpreted (`"chat"`, `"embedding"`, `"workflow"`, `"task"`, etc.)

The system automatically extracts type-specific fields based on the `log_type`. See [span types](/documentation/resources/reference/data-model#log-types) for complete specifications and the [Create span documentation](/api-reference/observe/logs/create-span) for all field details.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

## Request body

The request body should be an array of log objects. Each log object should contain trace and span information.


```json Chat Log
[
  {
    "id": "log_id_123",
    "log_type": "chat",
    "trace_unique_id": "trace_abc123",
    "span_unique_id": "span_xyz789",
    "span_name": "llm_call",
    "span_parent_id": null,
    "span_workflow_name": "customer_support",
    "input": "[{\"role\":\"user\",\"content\":\"Hello\"}]",
    "output": "{\"role\":\"assistant\",\"content\":\"Hi! How can I help?\"}",
    "model": "gpt-4o-mini",
    "usage": {
      "prompt_tokens": 10,
      "completion_tokens": 8,
      "total_tokens": 18
    },
    "timestamp": "2024-01-15T10:30:00Z",
    "start_time": "2024-01-15T10:29:50Z",
    "latency": 1.2,
    "status": "success"
  }
]
```

```json Workflow Log
[
  {
    "id": "workflow_log_456",
    "log_type": "workflow",
    "trace_unique_id": "trace_abc123",
    "span_unique_id": "span_workflow_001",
    "span_name": "customer_support_workflow",
    "span_parent_id": null,
    "span_workflow_name": "customer_support",
    "input": "{\"customer_query\":\"Order status?\",\"customer_id\":\"cust_123\"}",
    "output": "{\"status\":\"resolved\",\"result\":\"Order shipped\",\"steps\":5}",
    "timestamp": "2024-01-15T10:30:00Z",
    "start_time": "2024-01-15T10:29:50Z",
    "latency": 3.5,
    "status": "success"
  }
]
```

```json Task Log
[
  {
    "id": "task_log_789",
    "log_type": "task",
    "trace_unique_id": "trace_abc123",
    "span_unique_id": "span_task_002",
    "span_name": "fetch_order_details",
    "span_parent_id": "span_workflow_001",
    "span_workflow_name": "customer_support",
    "input": "{\"order_id\":\"order_12345\"}",
    "output": "{\"order_id\":\"order_12345\",\"status\":\"shipped\",\"tracking\":\"TRACK123\"}",
    "timestamp": "2024-01-15T10:29:55Z",
    "start_time": "2024-01-15T10:29:54Z",
    "latency": 0.8,
    "status": "success"
  }
]
```


## Examples


```python Python - Chat Log


url = "https://api.respan.ai/api/traces/ingest/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

logs = [
    {
        "id": "log_id_123",
        "log_type": "chat",
        "trace_unique_id": "trace_abc123",
        "span_unique_id": "span_xyz789",
        "span_name": "llm_call",
        "span_workflow_name": "customer_support",
        "input": '[{"role":"user","content":"Hello"}]',
        "output": '{"role":"assistant","content":"Hi! How can I help?"}',
        "model": "gpt-4o-mini",
        "usage": {
            "prompt_tokens": 10,
            "completion_tokens": 8,
            "total_tokens": 18
        },
        "timestamp": "2024-01-15T10:30:00Z",
        "start_time": "2024-01-15T10:29:50Z",
        "latency": 1.2
    }
]

response = requests.post(url, headers=headers, json=logs)
print(response.json())
```

```python Python - Workflow with Tasks


url = "https://api.respan.ai/api/traces/ingest/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

# Ingest a workflow with child tasks
logs = [
    # Parent workflow
    {
        "id": "workflow_log_001",
        "log_type": "workflow",
        "trace_unique_id": "trace_abc123",
        "span_unique_id": "span_workflow_001",
        "span_name": "customer_support_workflow",
        "span_parent_id": None,
        "span_workflow_name": "customer_support",
        "input": '{"customer_query":"Order status?","customer_id":"cust_123"}',
        "output": '{"status":"resolved","result":"Order shipped","steps":5}',
        "timestamp": "2024-01-15T10:30:00Z",
        "start_time": "2024-01-15T10:29:50Z",
        "latency": 3.5
    },
    # Child task
    {
        "id": "task_log_002",
        "log_type": "task",
        "trace_unique_id": "trace_abc123",
        "span_unique_id": "span_task_002",
        "span_name": "fetch_order_details",
        "span_parent_id": "span_workflow_001",
        "span_workflow_name": "customer_support",
        "input": '{"order_id":"order_12345"}',
        "output": '{"order_id":"order_12345","status":"shipped","tracking":"TRACK123"}',
        "timestamp": "2024-01-15T10:29:55Z",
        "start_time": "2024-01-15T10:29:54Z",
        "latency": 0.8
    }
]

response = requests.post(url, headers=headers, json=logs)
print(response.json())
```

```bash cURL - Chat Log
curl -X POST "https://api.respan.ai/api/traces/ingest/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '[{
    "id": "log_id_123",
    "log_type": "chat",
    "trace_unique_id": "trace_abc123",
    "span_unique_id": "span_xyz789",
    "span_name": "llm_call",
    "span_workflow_name": "customer_support",
    "input": "[{\"role\":\"user\",\"content\":\"Hello\"}]",
    "output": "{\"role\":\"assistant\",\"content\":\"Hi! How can I help?\"}",
    "model": "gpt-4o-mini",
    "usage": {
      "prompt_tokens": 10,
      "completion_tokens": 8,
      "total_tokens": 18
    },
    "timestamp": "2024-01-15T10:30:00Z",
    "start_time": "2024-01-15T10:29:50Z",
    "latency": 1.2
  }]'
```

```bash cURL - Workflow Log
curl -X POST "https://api.respan.ai/api/traces/ingest/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '[{
    "id": "workflow_log_001",
    "log_type": "workflow",
    "trace_unique_id": "trace_abc123",
    "span_unique_id": "span_workflow_001",
    "span_name": "customer_support_workflow",
    "span_workflow_name": "customer_support",
    "input": "{\"customer_query\":\"Order status?\",\"customer_id\":\"cust_123\"}",
    "output": "{\"status\":\"resolved\",\"result\":\"Order shipped\",\"steps\":5}",
    "timestamp": "2024-01-15T10:30:00Z",
    "start_time": "2024-01-15T10:29:50Z",
    "latency": 3.5
  }]'
```


## Response

```json 200 OK
{
  "success": true,
  "ingested_count": 1
}
```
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
await client.logs.ingestSpansFromTraces({
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LogsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.logs.<a href="/src/api/resources/logs/client/Client.ts">bulkCreateSpans</a>({ ...params }) -> Respan.BulkCreateSpansResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates multiple span entries in a single request. Useful for batch imports and CSV upload workflows.

- Up to **500** spans per request
- Per-row error handling (partial failures do not abort the batch)


- `logs` *array* **required**: Array of span objects (max 500). Each follows the same schema as the [Create span](/api-reference/observe/logs/create-span) endpoint.


```Python Python
import requests

url = "https://api.respan.ai/api/request-logs/bulk/"
api_key = "YOUR_RESPAN_API_KEY"
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}
data = {
    "logs": [
        {
            "model": "gpt-4o",
            "prompt_messages": [{"role": "user", "content": "What is 2+2?"}],
            "completion_message": {"role": "assistant", "content": "4"},
            "usage": {"prompt_tokens": 10, "completion_tokens": 1}
        },
        {
            "model": "gpt-4o",
            "prompt_messages": [{"role": "user", "content": "Summarize this."}],
            "completion_message": {"role": "assistant", "content": "The document discusses..."},
            "usage": {"prompt_tokens": 150, "completion_tokens": 50}
        }
    ]
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```TypeScript TypeScript
fetch('https://api.respan.ai/api/request-logs/bulk/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
  },
  body: JSON.stringify({
    logs: [
      {
        model: "gpt-4o",
        prompt_messages: [{role: "user", content: "What is 2+2?"}],
        completion_message: {role: "assistant", content: "4"},
        usage: {prompt_tokens: 10, completion_tokens: 1}
      },
      {
        model: "gpt-4o",
        prompt_messages: [{role: "user", content: "Summarize this."}],
        completion_message: {role: "assistant", content: "The document discusses..."},
        usage: {prompt_tokens: 150, completion_tokens: 50}
      }
    ]
  })
})
.then(response => response.json())
.then(data => console.log(data));
```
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
await client.logs.bulkCreateSpans({
    logs: [{
            "key": "value"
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

**request:** `Respan.BulkCreateSpansRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LogsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Traces
<details><summary><code>client.traces.<a href="/src/api/resources/traces/client/Client.ts">list</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a paginated list of traces matching your filters. This endpoint supports both `POST` (recommended for complex filters) and `GET` for simple queries.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

## Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `start_time` | ISO 8601 | 1 hour ago | Start of time range |
| `end_time` | ISO 8601 | Current time | End of time range |
| `page` | integer | 1 | Page number |
| `page_size` | integer | 50 | Results per page (max 1000) |
| `sort_by` | string | `-timestamp` | Sort field (prefix `-` for descending) |
| `environment` | string | All | Filter by environment |

### Supported Sort Fields

- `timestamp`, `start_time`, `end_time`, `duration`
- `total_cost`, `total_tokens`, `total_prompt_tokens`, `total_completion_tokens`
- `span_count`, `llm_call_count`, `error_count`

## Request Body (POST)

Use filters to refine results server-side. See the [Filters API Reference](/api-reference/reference/filters-api-reference) for complete operators and format documentation.


```json Request
{
  "filters": {
    "total_cost": {
      "operator": "gte",
      "value": [0.01]
    },
    "customer_identifier": {
      "operator": "",
      "value": ["user@example.com"]
    }
  }
}
```


### Available Filter Fields

- `trace_unique_id`, `customer_identifier`, `environment`
- `span_count`, `llm_call_count`, `error_count`
- `total_cost`, `total_tokens`, `total_prompt_tokens`, `total_completion_tokens`
- `duration`, `workflow_name` (span_workflow_name)
- Custom metadata via `metadata__your_field`

## Examples


```python Python


url = "https://api.respan.ai/api/traces/list/"
headers = {"Authorization": "Bearer YOUR_API_KEY", "Content-Type": "application/json"}
params = {
    "start_time": "2024-01-15T00:00:00Z",
    "end_time": "2024-01-15T23:59:59Z",
    "page_size": 20,
    "sort_by": "-total_cost"
}

body = {
    "filters": {
        "environment": {"operator": "", "value": ["production"]},
        "total_cost": {"operator": "gte", "value": [0.01]}
    }
}

response = requests.post(url, headers=headers, params=params, json=body)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/traces/list/?start_time=2024-01-15T00:00:00Z&end_time=2024-01-15T23:59:59Z&page_size=20&sort_by=-total_cost" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "total_cost": {"operator": "gte", "value": [0.01]},
      "environment": {"operator": "", "value": ["production"]}
    }
  }'
```


## Response


```json 200 OK
{
  "count": 150,
  "next": "https://api.respan.ai/api/traces/list/?page=2",
  "previous": null,
  "results": [
    {
      "id": "trace_abc123",
      "trace_unique_id": "trace_abc123",
      "start_time": "2024-01-15T10:30:00Z",
      "end_time": "2024-01-15T10:30:02.5Z",
      "duration": 2.5,
      "span_count": 5,
      "llm_call_count": 2,
      "total_prompt_tokens": 150,
      "total_completion_tokens": 75,
      "total_tokens": 225,
      "total_cost": 0.00345,
      "error_count": 0,
      "input": {
        "messages": [{"role": "user", "content": "Explain quantum computing"}]
      },
      "output": {
        "choices": [
          {
            "message": {"role": "assistant", "content": "Quantum computing is..."}
          }
        ]
      },
      "metadata": {"user_id": "user123", "session_id": "session456"},
      "customer_identifier": "user@example.com",
      "environment": "production",
      "trace_group_identifier": "workflow_v1",
      "name": "chat_completion",
      "model": "gpt-4"
    }
  ]
}
```


### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `trace_unique_id` | string | Unique trace identifier |
| `start_time` | datetime | When the trace started |
| `end_time` | datetime | When the trace ended |
| `duration` | float | Total duration in seconds |
| `span_count` | integer | Total spans in the trace |
| `llm_call_count` | integer | Number of LLM calls |
| `total_prompt_tokens` | integer | Sum of input tokens |
| `total_completion_tokens` | integer | Sum of output tokens |
| `total_tokens` | integer | Total tokens used |
| `total_cost` | float | Total cost in USD |
| `error_count` | integer | Number of errors |
| `input` | object | Root span's input (full object) |
| `output` | object | Root span's output (full object) |
| `metadata` | object | Custom metadata |
| `customer_identifier` | string | Customer/user identifier |
| `environment` | string | Environment (e.g., production, test) |
| `trace_group_identifier` | string | Workflow group identifier |
| `name` | string | Root span name |
| `model` | string | Primary model used |

## Error Responses

```json 400 Bad Request
{ "detail": "Invalid parameters or filters" }
```

```json 401 Unauthorized
{ "detail": "Your API key is invalid or expired, please check your API key at https://platform.respan.ai/platform/api/api-keys" }
```

```json 500 Internal Server Error
{ "detail": "Server error" }
```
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
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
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

Retrieves detailed information about a specific trace, including the complete span tree with full input/output for all spans. Supports both `GET` and `POST` methods.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

## Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `trace_unique_id` | string | Yes | Unique trace identifier |

## Query Parameters (Optional)

| Parameter | Type | Description |
|-----------|------|-------------|
| `environment` | string | Filter by environment |
| `timestamp` | ISO 8601 | Exact timestamp of the trace |
| `start_time` | ISO 8601 | Start of time range |
| `end_time` | ISO 8601 | End of time range |

## Examples


```python Python


trace_id = "trace_abc123"
url = f"https://api.respan.ai/api/traces/{trace_id}/"
headers = {"Authorization": "Bearer YOUR_API_KEY"}

response = requests.get(url, headers=headers)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/traces/trace_abc123/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json 200 OK
{
  "id": "trace_abc123",
  "trace_unique_id": "trace_abc123",
  "start_time": "2024-01-15T10:30:00Z",
  "end_time": "2024-01-15T10:30:02.5Z",
  "duration": 2.5,
  "span_count": 3,
  "llm_call_count": 2,
  "total_prompt_tokens": 150,
  "total_completion_tokens": 75,
  "total_tokens": 225,
  "total_cost": 0.00345,
  "error_count": 0,
  "metadata": {"user_id": "user123"},
  "customer_identifier": "user@example.com",
  "environment": "production",
  "span_tree": [
    {
      "id": "span_1",
      "span_unique_id": "span_1",
      "span_name": "chat_completion",
      "span_parent_id": null,
      "log_type": "CHAT",
      "timestamp": "2024-01-15T10:30:02Z",
      "start_time": "2024-01-15T10:30:00Z",
      "latency": 2.0,
      "trace_unique_id": "trace_abc123",
      "input": {
        "messages": [{"role": "user", "content": "Explain quantum computing"}],
        "model": "gpt-4",
        "temperature": 0.7
      },
      "output": {
        "id": "chatcmpl-abc123",
        "choices": [
          {
            "message": {"role": "assistant", "content": "Quantum computing is a revolutionary technology..."},
            "finish_reason": "stop"
          }
        ],
        "usage": {"prompt_tokens": 50, "completion_tokens": 75, "total_tokens": 125}
      },
      "model": "gpt-4",
      "prompt_tokens": 50,
      "completion_tokens": 75,
      "cost": 0.00345,
      "status": "success",
      "status_code": 200,
      "children": [
        {
          "span_unique_id": "span_2",
          "span_name": "tool_call",
          "span_parent_id": "span_1",
          "log_type": "FUNCTION",
          "start_time": "2024-01-15T10:30:00.5Z",
          "timestamp": "2024-01-15T10:30:01Z",
          "latency": 0.5,
          "input": {"tool_name": "search", "query": "quantum computing basics"},
          "output": {"results": ["Result 1", "Result 2"]},
          "children": []
        },
        {
          "span_unique_id": "span_3",
          "span_name": "summarize",
          "span_parent_id": "span_1",
          "log_type": "TASK",
          "start_time": "2024-01-15T10:30:01.5Z",
          "timestamp": "2024-01-15T10:30:02Z",
          "latency": 0.5,
          "input": {"text": "Long text to summarize..."},
          "output": {"summary": "Short summary"},
          "children": []
        }
      ]
    }
  ]
}
```


### Span Tree Structure

The `span_tree` field contains an array of root-level spans. Each span can have nested `children` spans, forming a hierarchical tree structure.

### Key Span Fields

| Field | Type | Description |
|-------|------|-------------|
| `span_unique_id` | string | Unique span identifier |
| `span_name` | string | Name of the operation |
| `span_parent_id` | string/null | Parent span ID (null for root) |
| `log_type` | string | Span type (CHAT, COMPLETION, FUNCTION, TASK, etc.) |
| `start_time` | datetime | When the span started |
| `timestamp` | datetime | When the span ended |
| `latency` | float | Duration in seconds |
| `input` | object | Full span input |
| `output` | object | Full span output |
| `model` | string | Model used (for LLM spans) |
| `prompt_tokens` | integer | Input tokens |
| `completion_tokens` | integer | Output tokens |
| `cost` | float | Cost in USD |
| `status` | string | Status (success, error) |
| `status_code` | integer | HTTP-like status code |
| `children` | array | Nested child spans |

## Error Responses

```json 404 Not Found
{ "error": "Trace not found" }
```

```json 401 Unauthorized
{ "detail": "Your API key is invalid or expired, please check your API key at https://platform.respan.ai/platform/api/api-keys" }
```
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

Deletes a single trace and all its spans by `trace_unique_id`. Removes data from both raw span storage and the aggregated trace table.

<Note>
ClickHouse uses lightweight deletes (async mutations), so the API cannot confirm whether the trace actually existed. The endpoint always returns `200` whether the trace was found or not.
</Note>

## Path Parameters


- `trace_unique_id` *string* **required**: Unique identifier of the trace to delete.


## Query Parameters


- `start_time` *string*: ISO 8601 start of time range for efficient lookup. Defaults to `end_time` minus 1 hour.

  
**Example**

```json
  "start_time": "2024-01-15T00:00:00Z"
  ```


- `end_time` *string*: ISO 8601 end of time range for efficient lookup. Defaults to current time.

  
**Example**

```json
  "end_time": "2024-01-15T23:59:59Z"
  ```


<Note>
Providing `start_time` and `end_time` is recommended for performance. These constrain the ClickHouse scan to the relevant time partition. If omitted, the API defaults to the last hour from the current time.
</Note>

## Examples


```python Python


trace_id = "trace_abc123"
url = f"https://api.respan.ai/api/traces/{trace_id}/"
headers = {"Authorization": "Bearer YOUR_API_KEY"}
params = {
    "start_time": "2024-01-15T00:00:00Z",
    "end_time": "2024-01-15T23:59:59Z"
}

response = requests.delete(url, headers=headers, params=params)
print(response.json())
```

```typescript TypeScript
const traceId = "trace_abc123";
const url = `https://api.respan.ai/api/traces/${traceId}/?start_time=2024-01-15T00:00:00Z&end_time=2024-01-15T23:59:59Z`;

const response = await fetch(url, {
  method: "DELETE",
  headers: { Authorization: "Bearer YOUR_API_KEY" },
});
const data = await response.json();
console.log(data);
```

```bash cURL
curl -X DELETE "https://api.respan.ai/api/traces/trace_abc123/?start_time=2024-01-15T00:00:00Z&end_time=2024-01-15T23:59:59Z" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json 200 OK
{
  "success": "Successfully deleted trace trace_abc123"
}
```


## Error Responses

```json 401 Unauthorized
{ "detail": "Your API key is invalid or expired, please check your API key at https://platform.respan.ai/platform/api/api-keys" }
```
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

<details><summary><code>client.traces.<a href="/src/api/resources/traces/client/Client.ts">retrieveTracesSummary</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves aggregated summary statistics for traces matching your filters.

Note: This endpoint is currently available at `/clickhouse/traces/summary/`. A version under `/api/` (`/api/traces/summary/`) is planned.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

## Query Parameters

Same as the List Traces endpoint.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `start_time` | ISO 8601 | 1 hour ago | Start of time range |
| `end_time` | ISO 8601 | Current time | End of time range |
| `environment` | string | All | Filter by environment |

## Request Body (POST)

Use filters to refine results server-side. See the [Filters API Reference](/api-reference/reference/filters-api-reference) for complete operators and format documentation.


```json Request
{
  "filters": {
    "environment": {
      "operator": "",
      "value": ["production"]
    }
  }
}
```


## Examples


```python Python


url = "https://api.respan.ai/clickhouse/traces/summary/"
headers = {"Authorization": "Bearer YOUR_API_KEY", "Content-Type": "application/json"}
params = {"start_time": "2024-01-15T00:00:00Z", "end_time": "2024-01-15T23:59:59Z"}
body = {"filters": {"environment": {"operator": "", "value": ["production"]}}}

response = requests.post(url, headers=headers, params=params, json=body)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/clickhouse/traces/summary/?start_time=2024-01-15T00:00:00Z&end_time=2024-01-15T23:59:59Z" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "environment": {"operator": "", "value": ["production"]}
    }
  }'
```


## Response


```json 200 OK
{
  "total_count": 150,
  "total_cost": 52.45,
  "total_prompt_tokens": 125000,
  "total_completion_tokens": 67500,
  "total_tokens": 192500,
  "average_cost": 0.3497,
  "average_prompt_tokens": 833,
  "average_completion_tokens": 450,
  "average_tokens": 1283,
  "total_duration": 450.5,
  "average_duration": 3.003,
  "total_span_count": 525,
  "average_span_count": 3.5,
  "total_llm_call_count": 300,
  "average_llm_call_count": 2.0,
  "total_error_count": 5,
  "error_rate": 0.033
}
```


## Error Responses

```json 400 Bad Request
{ "detail": "Invalid parameters or filters" }
```

```json 401 Unauthorized
{ "detail": "Your API key is invalid or expired, please check your API key at https://platform.respan.ai/platform/api/api-keys" }
```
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
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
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

Deletes multiple traces matching the given filters. Uses the same filter format as the [List Traces](/api-reference/observe/traces/list-traces) endpoint. Removes data from both raw span storage and the aggregated trace table.

<Warning>
The request body **must** contain a non-empty `filters` object. This prevents accidental deletion of all traces. Maximum **1,000 traces** per request — if the filter matches more, narrow your filters or use time-range pagination to delete in batches.
</Warning>

## Query Parameters


- `start_time` *string*: ISO 8601 start of time range. Defaults to `end_time` minus 1 hour.

  
**Example**

```json
  "start_time": "2024-01-15T00:00:00Z"
  ```


- `end_time` *string*: ISO 8601 end of time range. Defaults to current time.

  
**Example**

```json
  "end_time": "2024-01-15T23:59:59Z"
  ```


- `environment` *string*: Filter by environment (e.g., `production`, `staging`).


## Request Body


- `filters` *object* **required**: Filter object to select traces for deletion. Must be non-empty. Uses the same format as the [List Traces](/api-reference/observe/traces/list-traces) endpoint.

  **Available filter fields:**
  - `trace_unique_id`, `customer_identifier`, `environment`
  - `span_count`, `llm_call_count`, `error_count`
  - `total_cost`, `total_tokens`, `total_prompt_tokens`, `total_completion_tokens`
  - Custom metadata: `metadata__your_field`

  See the [Filters API Reference](/api-reference/reference/filters-api-reference) for complete operators and format documentation.

  
**Example**

```json
  {
    "filters": {
      "customer_identifier": {
        "operator": "=",
        "value": ["user@example.com"]
      }
    }
  }
  ```


## Examples


```python Python


url = "https://api.respan.ai/api/traces/bulk-delete/"
headers = {"Authorization": "Bearer YOUR_API_KEY", "Content-Type": "application/json"}
params = {
    "start_time": "2024-01-15T00:00:00Z",
    "end_time": "2024-01-15T23:59:59Z"
}

# Delete all traces for a specific customer
body = {
    "filters": {
        "customer_identifier": {
            "operator": "=",
            "value": ["user@example.com"]
        }
    }
}

response = requests.post(url, headers=headers, params=params, json=body)
print(response.json())
```

```typescript TypeScript
const url = "https://api.respan.ai/api/traces/bulk-delete/?start_time=2024-01-15T00:00:00Z&end_time=2024-01-15T23:59:59Z";

const response = await fetch(url, {
  method: "POST",
  headers: {
    Authorization: "Bearer YOUR_API_KEY",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    filters: {
      customer_identifier: {
        operator: "=",
        value: ["user@example.com"],
      },
    },
  }),
});
const data = await response.json();
console.log(data);
```

```bash cURL
curl -X POST "https://api.respan.ai/api/traces/bulk-delete/?start_time=2024-01-15T00:00:00Z&end_time=2024-01-15T23:59:59Z" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "customer_identifier": {
        "operator": "=",
        "value": ["user@example.com"]
      }
    }
  }'
```


### Delete specific traces by ID

```bash
curl -X POST "https://api.respan.ai/api/traces/bulk-delete/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "trace_unique_id": {
        "operator": "IN",
        "value": ["trace_abc123", "trace_def456", "trace_ghi789"]
      }
    }
  }'
```

### Delete traces with errors in a specific environment

```bash
curl -X POST "https://api.respan.ai/api/traces/bulk-delete/?environment=staging" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "error_count": {
        "operator": "gt",
        "value": [0]
      }
    }
  }'
```

## Response


```json 200 OK
{
  "deleted_count": 42,
  "message": "Successfully deleted 42 traces"
}
```

```json 200 No Matches
{
  "deleted_count": 0,
  "message": "No traces matched the given filters"
}
```

```json 400 Too Many Matches
{
  "error": "Filter matched more than 1000 traces. Narrow your filters or delete in smaller batches.",
  "matched_count": 1523
}
```

```json 400 Missing Filters
{
  "error": "Request body must contain a non-empty 'filters' list"
}
```


## Error Responses

```json 401 Unauthorized
{ "detail": "Your API key is invalid or expired, please check your API key at https://platform.respan.ai/platform/api/api-keys" }
```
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
    filters: {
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

Ingest a batch of spans to construct one or more traces. Use this to import historical data or programmatically build traces when SDK instrumentation isn't feasible.

<Note>
If you're starting fresh, we recommend using an SDK/integration (e.g., OpenAI Agents SDK) to capture traces automatically. This endpoint is best for bulk import and migration workflows.
</Note>

<Tip>Example project: [Github Link](https://github.com/respanai/respan-example-projects/tree/main/python/tracing/respan-tracing-sdk/logs-to-trace)</Tip>


## Body


- `body` *array* **required**: Array of span log objects. Each object corresponds to a span within a trace. Spans with the same `trace_unique_id` are grouped into a single trace. Parent-child relationships are inferred via `span_parent_id`. Aligns with the sample payload in the logs_to_trace example.


- `trace_unique_id` *string* **required**: Unique identifier for the trace. All spans with this value are grouped together.


- `span_unique_id` *string* **required**: Unique identifier for the span.


- `span_parent_id` *string*: Parent span ID; omit or set null for root spans.


- `span_name` *string*: Name of the span (e.g., "openai.chat", "workflow.start").


- `span_workflow_name` *string*: Nearest parent workflow name.


- `span_path` *string*: Nested path within the workflow (e.g., "joke_creation.store_joke").


- `start_time` *string*: RFC3339 UTC start timestamp.


- `timestamp` *string*: RFC3339 UTC end/event timestamp.


- `latency` *number*: Latency in seconds for the span operation.


- `input` *string*: Raw input string or JSON serialized string used by the span.


- `output` *string*: Raw output string or JSON serialized string produced by the span.


- `model` *string*: Model name used by the span (e.g., "gpt-3.5-turbo", "gpt-4o-mini").


- `encoding_format` *string*: Embedding encoding format for spans that generate embeddings (e.g., "float").


- `provider_id` *string*: LLM or service provider ID (e.g., "openai").


- `prompt_tokens` *integer*: Number of prompt tokens used (if applicable).


- `completion_tokens` *integer*: Number of completion tokens used (if applicable).


- `cost` *float*: Cost associated with the span (if applicable).


- `metadata` *object*: Custom attributes as a key-value object.


- `warnings` *string*: Warnings or notes captured during span execution.


- `disable_log` *boolean*: Set true to disable logging for the span in observability system.


- `disable_fallback` *boolean*: Disable fallback behavior for the span if supported.


- `respan_params` *object*: Additional Respan parameters (e.g., has_webhook, environment).


- `temperature` *number*: Controls randomness for LLM spans; typical range 0.0–1.0.


- `presence_penalty` *number*: Presence penalty parameter used in some LLM requests.


- `frequency_penalty` *number*: Frequency penalty parameter used in some LLM requests.


- `max_tokens` *integer*: Maximum tokens requested for completion/embedding generations.


- `stream` *boolean*: Whether streaming was enabled for the span.


- `prompt_messages` *array*: Array of messages sent to the LLM (each with role and content). Present for chat spans.


- `completion_message` *object*: Assistant message returned by the LLM (role/content). Present for chat spans.


```python Python


URL = "https://api.respan.ai/v1/traces/ingest"
headers = {
    "Authorization": f"Bearer {YOUR_RESPAN_API_KEY}",
    "Content-Type": "application/json",
}

payload = [
    {
        "trace_unique_id": "a-trace-id",
        "span_unique_id": "root-span-id",
        "span_name": "pirate_joke_plus_audience_reactions.workflow",
        "span_parent_id": None,
        "timestamp": "2025-09-08T07:46:19.041835Z",
        "start_time": "2025-09-08T07:46:14.007279Z",
        "span_workflow_name": "pirate_joke_plus_audience_reactions",
        "span_path": "",
        "provider_id": "",
        "model": "python",
        "input": "{\"args\": [], \"kwargs\": {}}",
        "output": "\"python\"",
        "encoding_format": "float",
        "latency": 5.034556,
        "respan_params": {"has_webhook": false, "environment": "prod"},
        "disable_log": false
    },
    {
        "trace_unique_id": "a-trace-id",
        "span_unique_id": "child-span-id",
        "span_name": "openai.chat",
        "span_parent_id": "root-span-id",
        "timestamp": "2025-09-08T07:46:14.617987Z",
        "start_time": "2025-09-08T07:46:14.007452Z",
        "span_workflow_name": "pirate_joke_generator",
        "span_path": "joke_creation",
        "provider_id": "openai",
        "model": "gpt-3.5-turbo",
        "input": "[{\"role\": \"assistant\", \"content\": \"Why did the opentelemetry developer go broke?\\n\\n\"}, {\"role\": \"user\", \"content\": \"Tell me a joke about opentelemetry\"}]",
        "output": "{\"role\": \"assistant\", \"content\": \"Why did the opentelemetry developer go broke?\\n\\n\"}",
        "prompt_messages": [
            {"role": "assistant", "content": "Why did the opentelemetry developer go broke?\\n\\n"},
            {"role": "user", "content": "Tell me a joke about opentelemetry"}
        ],
        "completion_message": {"role": "assistant", "content": "Why did the opentelemetry developer go broke?\\n\\n"},
        "encoding_format": "float",
        "prompt_tokens": 15,
        "completion_tokens": 10,
        "cost": 2.25e-05,
        "latency": 0.610535,
        "respan_params": {"has_webhook": false, "environment": "prod"},
        "disable_log": false
    }
]

resp = requests.post(URL, json=payload, headers=headers)
print(resp.status_code)
print(resp.text)
```

```typescript TypeScript
const URL = "https://api.respan.ai/v1/traces/ingest";
const headers = {
  Authorization: `Bearer ${YOUR_RESPAN_API_KEY}`,
  "Content-Type": "application/json",
};

const payload = [
  {
    trace_unique_id: "a-trace-id",
    span_unique_id: "root-span-id",
    span_name: "pirate_joke_plus_audience_reactions.workflow",
    span_parent_id: null,
    timestamp: "2025-09-08T07:46:19.041835Z",
    start_time: "2025-09-08T07:46:14.007279Z",
    span_workflow_name: "pirate_joke_plus_audience_reactions",
    span_path: "",
    provider_id: "",
    model: "python",
    input: "{\"args\": [], \"kwargs\": {}}",
    output: "\"python\"",
    encoding_format: "float",
    latency: 5.034556,
    respan_params: { has_webhook: false, environment: "prod" },
    disable_log: false
  },
  {
    trace_unique_id: "a-trace-id",
    span_unique_id: "child-span-id",
    span_name: "openai.chat",
    span_parent_id: "root-span-id",
    timestamp: "2025-09-08T07:46:14.617987Z",
    start_time: "2025-09-08T07:46:14.007452Z",
    span_workflow_name: "pirate_joke_generator",
    span_path: "joke_creation",
    provider_id: "openai",
    model: "gpt-3.5-turbo",
    input: "[{\"role\": \"assistant\", \"content\": \"Why did the opentelemetry developer go broke?\\n\\n\"}, {\"role\": \"user\", \"content\": \"Tell me a joke about opentelemetry\"}]",
    output: "{\"role\": \"assistant\", \"content\": \"Why did the opentelemetry developer go broke?\\n\\n\"}",
    prompt_messages: [
      { role: "assistant", content: "Why did the opentelemetry developer go broke?\\n\\n" },
      { role: "user", content: "Tell me a joke about opentelemetry" }
    ],
    completion_message: { role: "assistant", content: "Why did the opentelemetry developer go broke?\\n\\n" },
    encoding_format: "float",
    prompt_tokens: 15,
    completion_tokens: 10,
    cost: 2.25e-05,
    latency: 0.610535,
    respan_params: { has_webhook: false, environment: "prod" },
    disable_log: false
  }
];

fetch(URL, {
  method: "POST",
  headers,
  body: JSON.stringify(payload),
})
  .then((r) => r.json())
  .then((d) => console.log(d))
  .catch((e) => console.error(e));
```

```bash cURL
curl -X POST "https://api.respan.ai/v1/traces/ingest" \
  -H "Authorization: Bearer YOUR_RESPAN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "trace_unique_id": "a-trace-id",
      "span_unique_id": "root-span-id",
      "span_name": "pirate_joke_plus_audience_reactions.workflow",
      "span_parent_id": null,
      "timestamp": "2025-09-08T07:46:19.041835Z",
      "start_time": "2025-09-08T07:46:14.007279Z",
      "span_workflow_name": "pirate_joke_plus_audience_reactions",
      "span_path": "",
      "provider_id": "",
      "model": "python",
      "input": "{\"args\": [], \"kwargs\": {}}",
      "output": "\"python\"",
      "encoding_format": "float",
      "latency": 5.034556,
      "respan_params": { "has_webhook": false, "environment": "prod" },
      "disable_log": false
    },
    {
      "trace_unique_id": "a-trace-id",
      "span_unique_id": "child-span-id",
      "span_name": "openai.chat",
      "span_parent_id": "root-span-id",
      "timestamp": "2025-09-08T07:46:14.617987Z",
      "start_time": "2025-09-08T07:46:14.007452Z",
      "span_workflow_name": "pirate_joke_generator",
      "span_path": "joke_creation",
      "provider_id": "openai",
      "model": "gpt-3.5-turbo",
      "input": "[{\"role\": \"assistant\", \"content\": \"Why did the opentelemetry developer go broke?\\n\\n\"}, {\"role\": \"user\", \"content\": \"Tell me a joke about opentelemetry\"}]",
      "output": "{\"role\": \"assistant\", \"content\": \"Why did the opentelemetry developer go broke?\\n\\n\"}",
      "prompt_messages": [
        { "role": "assistant", "content": "Why did the opentelemetry developer go broke?\\n\\n" },
        { "role": "user", "content": "Tell me a joke about opentelemetry" }
      ],
      "completion_message": { "role": "assistant", "content": "Why did the opentelemetry developer go broke?\\n\\n" },
      "encoding_format": "float",
      "prompt_tokens": 15,
      "completion_tokens": 10,
      "cost": 0.0000225,
      "latency": 0.610535,
      "respan_params": { "has_webhook": false, "environment": "prod" },
      "disable_log": false
    }
  ]'
```


```json
{
  "status": "ok",
  "ingested_spans": 2,
  "created_traces": 1,
  "trace_ids": ["a-trace-id"],
  "errors": []
}
```


<Note>
Prerequisites for successful ingestion:
- Accurate timestamps for each span (start_time and/or timestamp) to preserve relative timing within a trace.
- Properly assigned trace and span IDs that reflect the correct parent-child relationships (trace_unique_id groups spans into a single trace; span_parent_id links children to their parents).
</Note>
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
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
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

<details><summary><code>client.traces.<a href="/src/api/resources/traces/client/Client.ts">ingestTracesViaOtlp</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send traces to Respan using the standard [OTLP/HTTP](https://opentelemetry.io/docs/specs/otlp/) protocol. Any OpenTelemetry-compatible SDK can export directly to this endpoint.

<Note>
For the easiest setup, use the [Respan tracing SDK](/documentation/features/tracing/traces/tracing-sdk) or the [OpenTelemetry integration](/integrations/tracing/native/open-telemetry) which auto-configures the exporter. This endpoint is for direct OTLP/HTTP access.
</Note>

## Authentication

```
Authorization: Bearer YOUR_API_KEY
```

## Content types

| Content-Type | Format | Description |
|---|---|---|
| `application/json` | OTLP/HTTP JSON | Standard OTLP JSON encoding |
| `application/x-protobuf` | OTLP/HTTP Protobuf | Binary protobuf encoding (`ExportTraceServiceRequest`) |

## Body

The request body follows the standard [OTLP `ExportTraceServiceRequest`](https://opentelemetry.io/docs/specs/otlp/#otlphttp-request) schema.


- `resourceSpans` *array* **required**: Array of resource spans. Each element represents spans from a single resource (service).


- `resource` *object*: Resource metadata for the spans.


- `attributes` *array*: Key-value attributes identifying the resource. Set `service.name` to identify your application.


- `scopeSpans` *array* **required**: Array of instrumentation scope spans.


- `scope` *object*: Instrumentation scope metadata (library name and version).


- `spans` *array* **required**: Array of span objects.


- `traceId` *string* **required**: Hex-encoded trace identifier (16 bytes / 32 hex chars).


- `spanId` *string* **required**: Hex-encoded span identifier (8 bytes / 16 hex chars).


- `parentSpanId` *string*: Hex-encoded parent span ID. Empty for root spans.


- `name` *string* **required**: Name of the span operation.


- `startTimeUnixNano` *string* **required**: Start time as nanoseconds since Unix epoch (string).


- `endTimeUnixNano` *string* **required**: End time as nanoseconds since Unix epoch (string).


- `status` *object*: Span status. `code`: `1` (OK) or `2` (ERROR). `message`: error description.


- `attributes` *array*: Span attributes as key-value pairs. See [Recognized attributes](#recognized-attributes) below.


- `events` *array*: Span events (e.g., exceptions). Each event has `name`, `timeUnixNano`, and `attributes`.


## Recognized attributes

### Gen AI semantic conventions

| Attribute key | Description |
|---|---|
| `gen_ai.request.model` | Requested model name |
| `gen_ai.response.model` | Model that actually responded |
| `gen_ai.request.temperature` | Temperature setting |
| `gen_ai.request.max_tokens` | Max token limit |
| `gen_ai.usage.prompt_tokens` | Input token count |
| `gen_ai.usage.completion_tokens` | Output token count |
| `gen_ai.usage.total_tokens` | Total token count |
| `gen_ai.prompt.{N}.role` | Message role (user, assistant, system) |
| `gen_ai.prompt.{N}.content` | Message content |
| `gen_ai.completion.{N}.role` | Response role |
| `gen_ai.completion.{N}.content` | Response content |

### Respan extensions

| Attribute key | Description |
|---|---|
| `respan.customer.identifier` | Customer/user identifier for filtering |
| `respan.customer.email` | Customer email |
| `respan.customer.name` | Customer display name |
| `respan.thread.id` | Thread/conversation identifier |
| `respan.trace_group.id` | Trace group for linking related traces |
| `respan.metadata` | JSON object merged into span metadata |
| `respan.entity.log_type` | Explicit span type override |

All other attributes are stored in the span's `metadata` and are queryable via the metadata filter in the Respan UI.

## OTLP value types

Attribute values are wrapped in typed objects per the OTLP spec:

| Wrapper key | Type | Example |
|---|---|---|
| `stringValue` | string | `{"stringValue": "hello"}` |
| `intValue` | int | `{"intValue": "42"}` |
| `doubleValue` | float | `{"doubleValue": 3.14}` |
| `boolValue` | bool | `{"boolValue": true}` |
| `arrayValue` | list | `{"arrayValue": {"values": [...]}}` |
| `kvlistValue` | dict | `{"kvlistValue": {"values": [{"key": "k", "value": {...}}]}}` |


```python Python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

exporter = OTLPSpanExporter(
    endpoint="https://api.respan.ai/api/v2/traces",
    headers={"Authorization": "Bearer YOUR_API_KEY"},
)

provider = TracerProvider()
provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)

tracer = trace.get_tracer("my-service")
with tracer.start_as_current_span("my-operation") as span:
    span.set_attribute("gen_ai.request.model", "gpt-4")
    span.set_attribute("respan.customer.identifier", "user_123")
```

```typescript TypeScript


const exporter = new OTLPTraceExporter({
    url: 'https://api.respan.ai/api/v2/traces',
    headers: {
        'Authorization': 'Bearer YOUR_API_KEY',
    },
});

const sdk = new NodeSDK({
    traceExporter: exporter,
});

sdk.start();
```

```bash cURL
curl -X POST "https://api.respan.ai/api/v2/traces" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "resourceSpans": [
      {
        "resource": {
          "attributes": [
            {"key": "service.name", "value": {"stringValue": "my-service"}}
          ]
        },
        "scopeSpans": [
          {
            "scope": {"name": "manual"},
            "spans": [
              {
                "traceId": "0af7651916cd43dd8448eb211c80319c",
                "spanId": "b7ad6b7169203332",
                "name": "my-operation",
                "startTimeUnixNano": "1700000000000000000",
                "endTimeUnixNano": "1700000001000000000",
                "status": {"code": 1},
                "attributes": [
                  {"key": "gen_ai.request.model", "value": {"stringValue": "gpt-4"}},
                  {"key": "respan.customer.identifier", "value": {"stringValue": "user_123"}}
                ]
              }
            ]
          }
        ]
      }
    ]
  }'
```


```json 200 OK
{
  "partialSuccess": {
    "rejectedSpans": 0,
    "errorMessage": ""
  }
}
```


### Response fields

| Field | Type | Description |
|---|---|---|
| `partialSuccess.rejectedSpans` | integer | Number of spans that failed to ingest |
| `partialSuccess.errorMessage` | string | Error description (empty on success) |

### Error responses

| Code | Description |
|---|---|
| `200 OK` | All spans accepted |
| `400 Bad Request` | Malformed payload |
| `401 Unauthorized` | Invalid or missing API key |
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
    resourceSpans: ["resourceSpans"]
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

## Threads
<details><summary><code>client.threads.<a href="/src/api/resources/threads/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Record&lt;string, unknown&gt;, Respan.ThreadsListResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint retrieves log threads based on specified filters and pagination parameters.

## Authentication

Requires API key authentication via Bearer token in the Authorization header.

## Query Params


- `page` *integer*: The page number to retrieve.


- `page_size` *integer*: The number of items per page. Maximum is 1000.


- `environment` *string*: This is controlled by the API key. A `prod` API key creates `prod` threads, `test` key creates `test` threads.


## Post params


- `filters` *object*: The filters to apply to the threads. For complete filter operators and examples, see the [Filters API Reference](/api-reference/reference/filters-api-reference).
  
**Properties**


- `thread_identifier` *string*: The identifier of the thread. Operators: "" (is), "in" (is in list)
      
**Properties**


- `operator` *string*: The operator to use. Operators: "" (is), "in" (is in list)

        
- `value` *array*: The value to filter by.


    
- `organization_key_id` *string*: The ID of the organization. Operators: "" (is), "not" (is not)
      
**Properties**


- `operator` *string*: The operator to use. Operators: "" (is), "not" (is not)

        
- `value` *array*: The value to filter by.


    
- `customer_identifier` *string*: Filter by customer ID Operators: "" (is), "not" (is not)
      
**Properties**


- `operator` *string*: The operator to use. Operators: "" (is), "not" (is not)

        
- `value` *array*: The value to filter by.


## Example
```python Python


url = "https://api.respan.ai/api/log_threads/?page_size=100"
payload = json.dumps({
  "filters": {
    "thread_identifier": {
      "operator": "in",
      "value": [
        "thread_identifier_1"
      ]
    }
  }
})
headers = {
  'Authorization': 'Bearer YOUR_API_KEY',
  'Content-Type': 'application/json'
}
response = requests.request("POST", url, headers=headers, data=payload)
print(response.text)
```


## Response
```json
{
  "results": [
    {
      "thread_identifier": "thread_id_1",
      "environment": "prod",
      "log_count": 21
    }
  ],
  "count": 1,
  "previous": null,
  "next": null,
  "current_filters": {
    "thread_identifier": {
      "operator": "in",
      "value": ["thread_id_1"]
    }
  },
  "filters_data": {
    "thread_identifier": {
      "display_name": "Thread ID",
      "metric": "thread_identifier",
      "operator_choices": [
        {"name": "is", "value": ""},
        {"name": "in", "value": "in"}
      ],
      "value_choices": [],
      "value_field_type": "text",
      "hidden": false
    },
    // Other available filters and their options...
  }
}
```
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
const pageableResponse = await client.threads.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.threads.list();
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
<details><summary><code>client.users.<a href="/src/api/resources/users/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Respan.UsersListResponse.Results.Item, Respan.UsersListResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The Users List endpoint allows you to retrieve customers with pagination and sorting.

## Authentication

<Note>Use your Respan API key in `Authorization: Bearer YOUR_API_KEY`.</Note>

## Query params
You can add these params to the **URL params**.
For example:
```
https://api.respan.ai/api/users/list/?page=1&page_size=50&sort_by=-first_seen&environment=prod
```


- `page` *number*: Page number.


- `page_size` *number*: The number of customers to return per page. Maximum is 1000.


- `sort_by` *string*: Sort field. Prefix with `-` for descending.

  Examples: `customer_identifier`, `-total_cost`, `email`, `-number_of_requests`.


- `environment` *string*: Filter by environment. Options: `prod`, `test`.


## Request example


```python Python

from urllib.parse import urlencode

base_url = "https://api.respan.ai/api/users/list/"
params = {
    "page": 1,
    "page_size": 50,
    "sort_by": "-first_seen",
    "environment": "prod",
}
url = f"{base_url}?{urlencode(params)}"
headers = {"Authorization": "Bearer YOUR_API_KEY"}

response = requests.get(url, headers=headers)
print(response.json())
```

```bash cURL
curl "https://api.respan.ai/api/users/list/?page=1&page_size=50&sort_by=-first_seen&environment=prod" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json
{
  "count": 51,
  "next": "https://api.respan.ai/api/users/list/?page=2",
  "previous": null,
  "results": [
    {
      "id": "user_123prod8264a3f4-40c7-476a-97d1-96908127ea21",
      "unique_organization_id": "8264a3f4-40c7-476a-97d1-96908127ea21",
      "customer_identifier": "user_123",
      "environment": "prod",
      "name": "John Doe",
      "email": "john@example.com",
      "first_seen": "2025-10-15T08:00:00Z",
      "last_active_timeframe": "2025-12-29T10:30:00Z",
      "active_days": 75,
      "number_of_requests": 15420,
      "total_tokens": 170000,
      "total_cost": 523.45,
      "average_latency": 1.23,
      "average_ttft": 0.45
    }
  ]
}
```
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
const pageableResponse = await client.users.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.users.list();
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

**request:** `Respan.UsersListRequest` 
    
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

<details><summary><code>client.users.<a href="/src/api/resources/users/client/Client.ts">search</a>({ ...params }) -> core.Page&lt;Respan.UsersSearchResponse.Results.Item, Respan.UsersSearchResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List customers with advanced filtering. Use POST when you need complex filters.

## Authentication

<Note>
Public API: use an API key.

- `Authorization: Bearer YOUR_API_KEY` (public API)
</Note>

The Users List endpoint allows you to list customers with advanced filtering using POST.

## Query params
You can add these params to the **URL params**.
For example:
```
https://api.respan.ai/api/users/list/?page=1&page_size=50&sort_by=-first_seen&environment=prod
```


- `page` *number*: Page number.


- `page_size` *number*: The number of customers to return per page. Maximum is 1000.


- `sort_by` *string*: Sort field. Prefix with `-` for descending.


- `environment` *string*: Filter by environment. Options: `prod`, `test`.


## POST params
You can add these params to the **body**:

```python
url = "https://api.respan.ai/api/users/list/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
}
data = {
    "filters": {
        "total_cost": {
            "operator": "gt",
            "value": [10.0]
        }
    }
}
response = requests.post(url, headers=headers, json=data)
```


- `filters` *object*: Filters to apply. Supported filter fields include:
  `customer_identifier`, `name`, `email`, `number_of_requests`, `total_tokens`, `total_cost`, `active_days`.


## Request example


```python Python


url = "https://api.respan.ai/api/users/list/"
headers = {"Authorization": "Bearer YOUR_API_KEY", "Content-Type": "application/json"}
payload = {
    "filters": {
        "email": {"operator": "contains", "value": ["example.com"]},
    }
}

resp = requests.post(url, headers=headers, json=payload)
print(resp.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/users/list/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "email": {
        "operator": "contains",
        "value": ["example.com"]
      }
    }
  }'
```


## Response


```json
{
  "count": 51,
  "next": "https://api.respan.ai/api/users/list/?page=2",
  "previous": null,
  "results": [
    {
      "id": "user_123prod8264a3f4-40c7-476a-97d1-96908127ea21",
      "unique_organization_id": "8264a3f4-40c7-476a-97d1-96908127ea21",
      "customer_identifier": "user_123",
      "environment": "prod",
      "name": "John Doe",
      "email": "john@example.com",
      "first_seen": "2025-10-15T08:00:00Z",
      "last_active_timeframe": "2025-12-29T10:30:00Z",
      "active_days": 75,
      "number_of_requests": 15420,
      "total_tokens": 170000,
      "total_cost": 523.45,
      "average_latency": 1.23,
      "average_ttft": 0.45
    }
  ]
}
```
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
const pageableResponse = await client.users.search();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.users.search();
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

Retrieves detailed information about a specific customer, including current budget usage.

## Authentication

<Note>
Public API: use an API key.

- `Authorization: Bearer YOUR_API_KEY` (public API)
</Note>

## Path params


- `customer_identifier` *string* **required**: Your unique identifier for this customer.


## Query params
You can add these params to the **URL params**.


- `environment` *string*: Specify environment if you are not using the default. Options: `prod`, `test`.


## Request example


```python Python


url = "https://api.respan.ai/api/users/user_123/"
headers = {"Authorization": "Bearer YOUR_API_KEY"}

resp = requests.get(url, headers=headers)
print(resp.json())
```

```bash cURL
curl "https://api.respan.ai/api/users/user_123/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json
{
  "id": 12345,
  "customer_identifier": "user_123",
  "unique_organization_id": "8264a3f4-40c7-476a-97d1-96908127ea21",
  "email": "john@example.com",
  "name": "John Doe",
  "environment": "prod",
  "organization": 456,
  "period_budget": 100.0,
  "budget_duration": "monthly",
  "total_period_usage": 45.67,
  "period_start": "2025-12-01T00:00:00Z",
  "period_end": null,
  "total_budget": null,
  "total_usage": 523.45,
  "total_requests": 15420,
  "total_prompt_tokens": 125000,
  "total_completion_tokens": 45000,
  "total_tokens": 170000,
  "total_cache_hits": 234,
  "average_latency": 1.23,
  "average_ttft": 0.45,
  "average_monthly_cost": 67.89,
  "top_models": {},
  "last_active": "2025-12-29T10:30:00Z",
  "created_at": "2025-10-15T08:00:00Z",
  "updated_at": "2025-12-29T10:30:00Z",
  "metadata": null,
  "markup_percentage": 0.0,
  "is_test": false,
  "blurred": null,
  "organization_key": null
}
```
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

Deletes a customer and all associated data.

<Warning>
This operation is irreversible. All usage data and settings for this customer will be permanently deleted.
</Warning>

## Authentication

<Note>
Public API: use an API key.

- `Authorization: Bearer YOUR_API_KEY` (public API)
</Note>

## Path params


- `customer_identifier` *string* **required**: Your unique identifier for this customer.


## Request example


```python Python


url = "https://api.respan.ai/api/users/user_123/"
headers = {"Authorization": "Bearer YOUR_API_KEY"}

resp = requests.delete(url, headers=headers)
print(resp.status_code)
```

```bash cURL
curl -X DELETE "https://api.respan.ai/api/users/user_123/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response

Returns `204 No Content` on success.


```text
204 No Content
```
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

Updates an existing customer. Use this to change budgets or contact info.

## Authentication

<Note>
Public API: use an API key.

- `Authorization: Bearer YOUR_API_KEY` (public API)
</Note>

## Path params


- `customer_identifier` *string* **required**: Your unique identifier for this customer.


## POST params
You can add these params to the **body**:

```python
url = "https://api.respan.ai/api/users/user_123/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
}
data = {
    "period_budget": 200.0,
    "metadata": {"plan": "pro"},
}
response = requests.patch(url, headers=headers, json=data)
```


- `email` *string*: Customer email address.


- `name` *string*: Customer display name.


- `metadata` *object*: Custom metadata associated with this customer (optional).


- `period_budget` *number*: Budget for the current period in USD. Set to `null` to remove the budget limit.


- `budget_duration` *string*: Budget renewal period. Options: `daily`, `weekly`, `monthly`.


- `total_budget` *number*: Total all-time budget limit across all periods (optional).


- `markup_percentage` *number*: Markup percentage applied to this customer's usage (optional).


## Request example


```python Python


url = "https://api.respan.ai/api/users/user_123/"
headers = {"Authorization": "Bearer YOUR_API_KEY", "Content-Type": "application/json"}
payload = {"period_budget": 200.0, "metadata": {"plan": "pro"}}

resp = requests.patch(url, headers=headers, json=payload)
print(resp.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/users/user_123/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "period_budget": 200.0,
    "metadata": { "plan": "pro" }
  }'
```


## Response

Returns the updated customer object (same structure as the GET detail endpoint).


```json
{
  "id": 12345,
  "customer_identifier": "user_123",
  "unique_organization_id": "8264a3f4-40c7-476a-97d1-96908127ea21",
  "email": "john@example.com",
  "name": "John Doe",
  "environment": "prod",
  "organization": 456,
  "period_budget": 200.0,
  "budget_duration": "monthly",
  "total_period_usage": 45.67,
  "period_start": "2025-12-01T00:00:00Z",
  "period_end": null,
  "total_budget": null,
  "total_usage": 523.45,
  "total_requests": 15420,
  "total_prompt_tokens": 125000,
  "total_completion_tokens": 45000,
  "total_tokens": 170000,
  "total_cache_hits": 234,
  "average_latency": 1.23,
  "average_ttft": 0.45,
  "average_monthly_cost": 67.89,
  "top_models": {},
  "last_active": "2025-12-29T10:30:00Z",
  "created_at": "2025-10-15T08:00:00Z",
  "updated_at": "2025-12-29T10:30:00Z",
  "metadata": {
    "plan": "pro"
  },
  "markup_percentage": 0.0,
  "is_test": false,
  "blurred": null,
  "organization_key": null
}
```


<Tip>
To remove a budget limit, set `period_budget` to `null`.
</Tip>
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

## OpenAI compatible parameters 
To use [Respan parameters](/api-reference/develop/gateway/create-chat-completion#respan-parameters), you can pass them in the `extra_body` parameter if you're using the OpenAI SDK.

<Note>
**Environment Switching**: Respan doesn't support an `env` parameter in API calls. To switch between environments (test/production), use different API keys - one for your test environment and another for production. You can manage these keys in your [API Keys settings](https://platform.respan.ai/platform/api/api-keys).
</Note>


{/* ```Python OpenAI Python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.respan.ai/api/",
    api_key="YOUR_RESPAN_API_KEY",
)

response = client.chat.completions.create(
    model="gpt-3.5-turbo",
    messages=[{"role":"user", "content":"Tell me a long story"}],
    stream=True,
    extra_body={"metadata": {"session_id": "session_11"}}
)
```

```TypeScript OpenAI TypeScript


const client = new OpenAI({
  baseURL: "https://api.respan.ai/api",
  apiKey: process.env.RESPAN_API_KEY,
});

const response = await client.chat.completions
  .create({
    messages: [{ role: "user", content: "Say this is a test" }],
    model: "gpt-3.5-turbo",
    // @ts-expect-error
    metadata: {"session_id": "session_11"}
  })
  .asResponse();

console.log(await response.json());

``` * /}
```python Python

def demo_call(input, 
              model="gpt-4o-mini",
              token="YOUR_RESPAN_API_KEY"
              ):
    headers = {
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {token}',
    }

    data = {
        'model': model,
        'messages': [{'role': 'user', 'content': input}],
    }

    response = requests.post('https://api.respan.ai/api/chat/completions', headers=headers, json=data)
    return response

messages = "Say 'Hello World'"
print(demo_call(messages).json())
```

```TypeScript TypeScript
fetch('https://api.respan.ai/api/chat/completions', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
  },
    body: JSON.stringify({
        model: 'gpt-4o-mini',
        messages: [{role: 'user', content: "Say 'Hello World'"}]
    })
})
.then(response => response.json())
.then(data => console.log(data));
```

```bash Bash
curl -X POST "https://api.respan.ai/chat/completions" 
-H "Content-Type: application/json" 
-H "Authorization: Bearer Your_Respan_API_Key" 
-d "{
  "model": "gpt-4o-mini",
  "messages": [{"role": "user", "content": "Hello"}],
}"
```

```PHP PHP
<?php
  $ch = curl_init();
    
  curl_setopt($ch, CURLOPT_URL, "https://api.respan.ai/chat/completions");
  curl_setopt($ch, CURLOPT_POST, 1);
  curl_setopt($ch, CURLOPT_HTTPHEADER, array(
    "Content-Type: application/json",
    "Authorization: Bearer Your_Respan_API_Key",
  ));
  curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode(array(
    "model" => "gpt-4o-mini",
    "messages" => array(["role" => "user", "content" => "Hello"]),
  )));
    
  $response = curl_exec($ch);
  curl_close($ch);
?>
```

```Go Go
package main

  "bytes"
  "net/http"
)
    
func main() {
  url := "https://api.respan.ai/chat/completions"
  method := "POST"
    
  payload := []byte(`{
    "model" : "gpt-4o-mini",
    "messages": [{"role": "user", "content": "Hello"}],
  }`)
    
  client := &http.Client{}
  req, err := http.NewRequest(method, url, bytes.NewBuffer(payload))
    
  if err != nil {
    panic(err)
  }
    
  req.Header.Add("Content-Type", "application/json")
  req.Header.Add("Authorization", "Bearer Your_Respan_API_Key")
    
  res, err := client.Do(req)
  defer res.Body.Close()
}
```


{/* ```python Python


response = respan_generate(**params)

def  respan_generate(
                messages,
                api_key=os.getenv("RESPAN_API_KEY"),
                url="https://api.respan.ai/api/chat/completions",
                **kwargs
                ):
    print("Calling: ",url)
    headers = {
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {api_key}',
    }
    data = {
        "messages": messages,
        **kwargs
    }

    response = requests.post(url=url, headers=headers, json=data)
    return response

params ={"messages": [{"role": "user", "content": "Hello"}], 
         "model": "gpt-3.5-turbo", 
         "stream": False, 
         "max_tokens": 100
         }

```

```TypeScript TypeScript
// Define the function with TypeScript
fetch('https://api.respan.ai/api/chat/completions', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer {YOUR_RESPAN_API_KEY}'
  }
    body: JSON.stringify({
        model: 'gpt-3.5-turbo',
        messages: [{role: 'user', content: "Say 'Hello World'"}]
    })
})
.then(response => response.json())
.then(data => console.log(data));
```

```bash cURL
curl -X POST "https://api.respan.ai/api/chat/completions" \
-H "Content-Type: application/json" \
-H "Authorization: Bearer {YOUR_RESPAN_API_KEY}" \
-d '{
  "messages": [
    {
      "role": "user",
      "content": "Hello"
    }
  ],
  "model": "gpt-3.5-turbo",
  "stream": false,
  "max_tokens": 100
}'
``` * /}


- `messages` *array* **required**: List of messages to send to the endpoint in the [OpenAI style](https://platform.openai.com/docs/api-reference/chat/create#chat-create-messages), each of them following this format:
  ```json
  messages=[
    {"role": "system", // Available choices are user, system or assistant
     "content": "You are a helpful assistant."
    },
    {"role": "user", "content": "Hello!"}
  ]
  ```
  
**Properties**


- `type` *string*: The type of response format. Options: `json_object`, `json_schema` or `text`


  <strong>Image processing:</strong> If you want to use the image processing feature, you need to use the following format to upload the image.
  
**Example**

```json
{
  "role": "user",
  "content": [
    {
        "type": "text",
        "text": "What's in this image?"
    },
    {
        "type": "image_url",
        "image_url": {
        "url": "https://as1.ftcdn.net/v2/jpg/01/34/53/74/1000_F_134537443_VendrqyXIWyHrZgxdIsfyKUost734JDP.jpg"
        }
    }
  ]
}
```


- `model` *string* **required**: Specify which model to use. See the list of model
  [here](/integrations/overview/overview)

<Note> This parameter will be overridden by the `loadbalance_models` parameter.</Note>


- `stream` *boolean*: Whether to stream back partial progress token by token


- `tools` *array[dict]*: A list of tools the model may call. Currently, only functions are supported as a tool. Use this to provide an array of functions the model may generate JSON inputs for.
  
**Example**

```json
  {
      "type": "function",
      "function": {
        "name": "get_current_weather",
        "description": "Get the current weather in a given location",
        "parameters": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state, e.g. San Francisco, CA"
            },
            "unit": {
              "type": "string",
              "enum": ["celsius", "fahrenheit"]
            }
          },
          "required": ["location"]
        }
      }
    }
```


- `tool_choice` *dict*: Controls which (if any) tool is called by the model. `none` means the model will not call any tool and instead generates a message. `auto` means the model can pick between generating a message or calling one or more tools. required means the model must call one or more tools. 

`none` is the default when no tools are present. `auto` is the default if tools are present.

Specifying a particular tool via the code below forces the model to call that tool.
  ```json
  {
    "type": "function",
    "function": {"name": "name_of_the_function"},
  }
```


- `frequency_penalty` *number*: Specify how much to penalize new tokens based on their existing frequency in
  the text so far. Decreases the model's likelihood of repeating the same line
  verbatim


- `max_tokens` *number*: Maximum number of tokens to generate in the response


- `temperature` *number*: Controls randomness in the output in the range of 0-2, higher temperature will
  a more random response.


- `n` *number*: How many chat completion choices are generated for each input message.

  <strong>Caveat!</strong> While this can help improve generation quality by picking the optimal choice, this could also lead to more token usage.


{/* Add this to the concept page * /}


- `logprobs` *boolean*: Whether to return log probabilities of the output tokens or not. If true, returns the log probabilities of each output token returned in the `content` of `message`.


- `echo` *boolean*: Echo back the prompt in addition to the completion


{/* Add this to the concept page * /}


- `stop` *array[string]*: Stop sequence


{/* Add this to the concept page * /}


- `presence_penalty` *number*: Specify how much to penalize new tokens based on whether they appear in the
  text so far. Increases the model's likelihood of talking about new topics


{/* Add this to the concept page * /}

{/* Add this to the concept page * /}


- `logit_bias` *dict*: Used to modify the probability of tokens appearing in the response


- `response_format` *object*: An object specifying the format that the model must output. Compatible with GPT-4 Turbo and all GPT-3.5 Turbo models newer than gpt-3.5-turbo-1106.

Setting to `{ "type": "json_object" }` enables JSON mode, which guarantees the message the model generates is valid JSON.

If you want to specify your own output structure, use `{ "type": "json_schema", "json_schema": {...your shema}}`. For more reference, please check OpenAI's guide on [structured output](https://platform.openai.com/docs/guides/structured-outputs?api-mode=responses)

You must have a "json" as a keyword in the prompt to use this feature.

  
**Properties**


- `type` *string* **required**: The type of response format. options: `json_object`, `json_schema` and `text`


    
**Vertex AI example (special case)**

If you are using Vertex AI and want to use JSON mode, you should specify a `response_schema` in the `response_format` parameter. Check the [details of response schema here.](https://json-schema.org/understanding-json-schema/reference/string)
```python Example.py
response_schema = {
    "type": "array", # or "string", "number", "object", "boolean"....
    "items": { # items only for array type
        "type": "object", 
        "properties": {  # properties only for object type
          "number": { "type": "number" },
          "street_name": { "type": "string" },
          "street_type": { "enum": ["Street", "Avenue", "Boulevard"] }
        } 
    },
}

response_format={
        "type": "json_object",
        "response_schema": response_schema,
    },
```


- `parallel_tool_calls` *boolean*: Whether to enable parallel function calling during tool use.


## How to pass Respan parameters

Respan parameters can be passed in **three ways**. All can be used simultaneously; later layers override earlier ones.

### 1. Top-level body fields (simplest)

Most Respan params are accepted directly at the top level of the request body alongside standard OpenAI fields:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.respan.ai/api/",
    api_key="YOUR_API_KEY",
)

response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Hello"}],
    extra_body={
        "customer_identifier": "user_123",
        "metadata": {"feature": "chatbot"},
    },
)
```

### 2. Nested under `respan_params` (explicit namespacing)

For clarity or when using the standard API (not OpenAI SDK), nest under `respan_params`:

```json
{
  "model": "gpt-4o",
  "messages": [{"role": "user", "content": "Hello"}],
  "respan_params": {
    "customer_identifier": "user_123",
    "metadata": {"session": "abc"},
    "disable_log": false
  }
}
```

**Legacy name:** `keywordsai_params` is still accepted and merged into `respan_params`.

### 3. Header (base64-encoded JSON)

Send a `X-Data-Respan-Params` header with base64-encoded JSON:

```bash
PARAMS=$(echo -n '{"customer_identifier":"user_123","disable_log":false}' | base64)

curl -X POST https://api.respan.ai/api/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "X-Data-Respan-Params: $PARAMS" \
  -d '{"model": "gpt-4o", "messages": [{"role": "user", "content": "Hello"}]}'
```

**Legacy header:** `X-Data-Keywordsai-Params` is still accepted.

### Merge order

When multiple layers are used:

```
final = {**header_params, **body_respan_params, **body_top_level}
```

Body top-level wins over nested `respan_params`, which wins over header.


<Note>
All Respan parameters documented below are accepted by every gateway endpoint: Chat Completions, Responses API, Embeddings, Audio (transcriptions/speech), Anthropic passthrough, Google AI passthrough, AssemblyAI passthrough, and Batch API.
</Note>

## Respan parameters
See how to make a standard Respan API call in the [Gateway Quickstart](/documentation/features/gateway/gateway-quickstart) guide.
### Generation parameters


- `load_balance_group` *object*: Balance the load of your requests between different models. See the [details of load balancing
  here.](/documentation/features/gateway/advanced-configuration#load-balancing)
<Note> The proxy will pick one model from the group and override the `model` parameter </Note>
  
**Example**

```json
{
// you don't need to specify the model parameter, otherwise, the model parameter will overwrite the load balance group
    "messages": [
        {
            "role": "user",
            "content": "Hi, how are you?"
        }
    ],
    "load_balance_group": {
        "group_id":"THE_GROUP_ID" // from Load balancing page
    }
}
```

    
**Example code with adding credentials**

The `models` field will overwrite the `load_balance_group` you specified in the UI.
```json
{
  "load_balance_group": {
      "group_id":"THE_GROUP_ID", // from Load balancing page
      "models": [
        {
          "model": "azure/gpt-35-turbo",
          "weight": 1
        },
        {
          "model": "azure/gpt-4",
          "credentials": { // add your own credentials if you want to use your own Azure credentials or custom model name
              "api_base": "Your own Azure api_base",
              "api_version": "Your own Azure api_version",
              "api_key": "Your own Azure api_key"
          },
          "weight": 1
        } 
      ]
  }
}
```


- `fallback_models` *array*: Specify the list of backup models (ranked by priority) to respond in case of a
  failure in the primary model. See the [details of fallback models
  here.](/documentation/features/gateway/advanced-configuration#fallback-models)
    
**Example**

```json
{
  // ...other parameters...
    "fallback_models": [
      "gemini/gemini-pro",
      "mistral/mistral-small",
      "gpt-4o"
    ]
}
```


- `customer_credentials` *object*: You can pass in your customer's credentials for [supported providers](/documentation/admin/llm-provider-keys) and use their credits when our proxy is calling models from those providers. <br/>See details [here](/documentation/admin/llm-provider-keys)

**Example**

```json
"customer_credentials": {

  "openai": {
    "api_key": "YOUR_OPENAI_API_KEY",
  }
}
```


- `credential_override` *object*: One-off credential overrides. Instead of using what is uploaded for each provider, this targets credentials for individual models. 

Go to [provider page](/integrations/overview/overview) to see how to add your own credentials and override them for a specific model.
  
**Example**

```json
"credential_override": {
    "azure/gpt-4o":{ // override for a specific model.
      "api_key": "your-api-key",
      "api_base": "your-api-base-url",
      "api_version": "your-api-version",
    }
  }
```


- `cache_enabled` *boolean*: Enable or disable caches. Check the [details of caches here.](/documentation/features/gateway/advanced-configuration#caches)

**Example**

```json
{
    "cache_enabled": true
}
```


- `cache_ttl` *number*: This parameter specifies the time-to-live (TTL) for the cache in seconds. 

<Note>It's optional and the default value is 30 **days** now.</Note>

**Example**

```json
{
    "cache_ttl": 3600 // in seconds
}
```


- `cache_options` *boolean*: This parameter specifies the cache options. Currently we support `cache_by_customer` option, you can set it to `true` or `false`. If `cache_by_customer` is set to `true`, the cache will be stored by the customer identifier.

<Note>It's an optional parameter</Note>
```json
{
    "cache_options": { // optional
        "cache_by_customer": true // or false
    }
}
```


<Note>
- OpenAI-style responses surface cached prompt tokens in `usage.prompt_tokens_details.cached_tokens`. When cache entries are created, `usage.prompt_tokens_details.cache_creation_tokens` may be present.
- Anthropic-style responses also include `usage.cache_read_input_tokens` (tokens read from cache) and `usage.cache_creation_input_tokens` (tokens added to cache). Depending on the model/provider, you may see both the `prompt_tokens_details` and `cache_*` fields.
- If caching didn’t occur for a call, these values are `0` or may be omitted by the provider.
</Note>


- `prompt` *object*: The prompt template to use for the completion. You can build and deploy prompts in the [Prompt Management](/documentation/features/prompt-management/manage-prompts).

  
**Properties**


- `prompt_id` *string* **required**: The ID of the prompt to use. You can find this on the Prompts page.

    
- `variables` *object*: The variables to replace in the prompt template. Values can be plain strings or **typed prompt objects** for [prompt composition](/documentation/features/prompt-management/manage-prompts#prompt-composition).

      To reference another prompt as a variable, pass a typed object instead of a string:
      ```json
      {
        "variables": {
          "regular_var": "plain string value",
          "composed_var": {
            "_type": "prompt",
            "prompt_id": "CHILD_PROMPT_ID",
            "version": 1,
            "variables": {
              "child_var": "value"
            }
          }
        }
      }
      ```
      Typed prompt variable fields:
      - `_type` — must be `"prompt"`
      - `prompt_id` — the child prompt ID
      - `version` — integer or `"latest"` (optional, defaults to deployed version)
      - `variables` — nested variables for the child prompt (optional)

      The child prompt is rendered first, flattened to plain text, and injected into the parent. Max depth is **2**; circular references return HTTP 400. Resolved values appear in logs as `_rendered_result`.

    
- `version` *number or string*: The prompt version to use.
      - Omit to use the deployed live version.
      - Set to a specific number (e.g., 3) to pin that version.
      - Use the reserved keyword "latest" to use the most recent draft version (not deployed). Useful for testing.


- `echo` *boolean*: With echo on, the response body will have an extra field. This is an optional parameter.
```json
  "prompt_message" [an array of messages]
```


- `override` *boolean*: Turn on override to use params in `override_params` instead of the params in the prompt.
```json
{
  "override": true,
}

```


- `override_params` *boolean*: You can put any OpenAI chat/completions parameters here to override the prompt's parameters. This will only work if `override` is set to `true`.
```json
{
  "override_params": {
    "temperature": 0.5,
    "max_tokens": 100
  }
}
```


- `override_config` *object*: This parameter allows you to control how you can override the parameters in the prompt.
  
    
**Properties**


- `messages_override_mode` *string*: `append`: append the new messages to the existing messages
            
            `override`: override the existing messages


    
**Example**

```python {4-5}
    request_body = {
        "prompt": {
            "prompt_id": "xxxxxx",
            "override_config": {"messages_override_mode": "append"}, # append or override
            "override_params": {"messages": [{"role": "user", "content": "5"}]},
        }
    }
```


- `schema_version` *integer*: Controls the prompt merge strategy.
  - `1` (default, legacy): uses `override` flag logic — when `override=true`, prompt config wins; when `override=false`, request body wins for conflicts.
  - `2` (recommended): prompt config always wins. Uses prepend/instructions-style merging. Supports the `patch` field. Requires raw HTTP requests — OpenAI SDKs strip v2 fields. See [Prompt schema](/documentation/features/prompt-management/manage-prompts#prompt-schema).


- `patch` *object*: Additional parameter overrides applied in v2 mode (`schema_version=2`). Must **not** contain `messages` or `input`. Useful for overriding fields like `temperature` or `max_tokens` while letting the prompt config control messages and model.
```json
{
  "patch": {
    "temperature": 0.9,
    "max_tokens": 500
  }
}
```


    
**Example**

```json
{
"prompt": {
      "prompt_id": "prompt_id", //paste this from the prompt management page
      "variables": {
        "variable_name": "variable_value"
      },
      // "echo": true //optional parameter
    }
}
```

    
**Prompt composition example**

```json
{
  "prompt": {
    "prompt_id": "PARENT_PROMPT_ID",
    "override": true,
    "variables": {
      "request": "dispute a charge from last month",
      "conversation": {
        "_type": "prompt",
        "prompt_id": "CHILD_PROMPT_ID",
        "version": 2,
        "variables": {
          "customer_name": "Sarah",
          "department": "billing"
        }
      }
    }
  }
}
```

    
**v2 merge mode example**

```json
{
  "prompt": {
    "prompt_id": "YOUR_PROMPT_ID",
    "schema_version": 2,
    "variables": {
      "task_description": "Square a number"
    },
    "patch": {
      "temperature": 0.9,
      "max_tokens": 500
    }
  }
}
```
With `schema_version=2`, the prompt config always wins for conflicting fields. The `patch` object lets you override non-message parameters like `temperature` and `max_tokens`. The `patch` must **not** contain `messages` or `input`.


- `retry_params` *object*: Enable or disable retries and set the number of retries and the time to wait before retrying. Check the [details of retries here.](/documentation/features/gateway/advanced-configuration#retries)
  
**Properties**


- `retry_enabled` *boolean* **required**: Enable or disable retries.

    
- `num_retries` *number*: The number of retries to attempt.

    
- `retry_after` *number*: The time to wait before retrying in seconds.


- `disable_log` *boolean*: When set to true, only the request and [performance
  metrics](/documentation/features/monitoring/metrics) will be recorded, input
  and output messages will be omitted from the log.


- `model_name_map` *object*: <Note>This parameter is for Azure deployment only!! </Note>
We understand that you may have a custom name for your Azure deployment. Respan is using the model's origin name which may not be able to match your deployment. You can use this parameter to map the default name to your custom name. 
    
**Example**

```json
{
    "model": "azure/gpt-4o",
    "model_name_map": {
      "original_model_name": "azure/your_custom_model_name"
      // e.g, "azure/gpt-4o": "azure/{your gpt-4o's deployment name}"
    }
}
```


- `models` *array*: Specify the list of models for the Respan LLM router to choose between. 
  If not specified,{" "}
  <strong>all models</strong> will be used. See the list of models
  [here](/integrations/overview/overview)

If only one model is specified, it will be treated as if the `model` parameter is used and the router will not trigger.

When the `model` parameter is used, the router will not trigger, and this parameter behaves as `fallback_models`.


- `exclude_providers` *array*: The list of providers to exclude from the LLM router's selection. All models under the provider will be excluded. See the list of providers [here](/integrations/overview/overview)

This only excludes providers in the LLM router, if `model` parameter takes precedence over this parameter, and`fallback_models` and [safety net](/documentation/features/monitoring/notifications/subscribe-alerts) will still use the excluded models to catch failures.


- `exclude_models` *array*: The list of models to exclude from the LLM router's selection. See the list of models [here](/integrations/overview/overview)

This only excludes models in the LLM router, if `model` parameter takes precedence over this parameter, and`fallback_models` and [safety net](/documentation/features/monitoring/notifications/subscribe-alerts) will still use the excluded models to catch failures.


### Observability parameters


- `metadata` *dict*: You can add any key-value pair to this metadata field for your reference. Check the [details of metadata here.](/documentation/features/tracing/spans/span-fields-parameters#custom-properties)

Contact team@respan.ai if you need extra parameter support for your use case.


**Example**

```json
{
  "metadata": {
    "my_key": "my_value"
    // Add any key-value pair here
  }
}
```


- `custom_identifier` *string*: You can use this parameter to send an extra custom tag with your request. This will help you to identify LLM spans faster than `metadata` parameter, because it's indexed. You can see it in Spans with name `Custom ID` field.


**Example**

```json
{
  "custom_identifier": "my_value"
}
```


- `customer_identifier` *string*: Use this as a tag to identify the user associated with the API call. See the [details of customer identifier here.](/documentation/features/user-analytics/customer-identifier)
  
**Example**

```json
{
    //...other_params,
    "customer_identifier": "user_123"
}
```




- `thread_identifier` *string*: Group logs into a conversation thread. Logs with the same `thread_identifier` are grouped together.

**Example**

```json
{
  "thread_identifier": "conversation_abc123"
}
```


- `disable_log` *boolean*: When `true`, omits input/output messages from the log. Metrics (tokens, cost, latency) are still recorded. Useful for privacy-sensitive requests.

**Example**

```json
{
  "disable_log": true
}
```



- `properties` *object*: Typed metadata that preserves native types (numbers, booleans, nested objects). Unlike `metadata` which coerces all values to strings, `properties` stores values as-is. Filter in the dashboard with `properties__<key>`.

**Example**

```json
{
  "properties": {
    "token_budget": 4096,
    "is_production": true,
    "user": {"tier": "enterprise", "region": "us-east"}
  }
}
```

- `customer_params` *object*: Pass the customer's parameters in the API call to monitor the user's data in the Respan platform. See how to get insights into your users' data [here](/api-reference/observe/users/update-user)
  
**Properties**


- `customer_identifier` *string* **required**: The unique identifier for the customer. It can be any string.


- `group_identifier` *string*: Group identifier. Use group identifier to group spans together.


- `name` *string*: The name of the customer. It can be any string.


- `email` *string*: The email of the customer. It shoud be a valid email.


- `period_start` *string*: The start date of the period. It should be in the format `YYYY-MM-DD`.


- `period_end` *string*: The start date of the period. It should be in the format `YYYY-MM-DD`.


- `budget_duration` *string*: Choices are `yearly`, `monthly`, `weekly`, and `daily`


- `period_budget` *float*: The budget for the period. It should be a float.


- `markup_percentage` *float*: The markup percentage for the period. Usage report of your customers through this key will be increased by this percentge.


- `total_budget` *float*: The total budget for a user.


- `request_breakdown` *boolean*: Adding this returns the summarization of the response in the response body. If streaming is on, the metrics will be streamed as the last chunk.

  
**Properties**


    ```json Regular Response
{
  "id": "chatcmpl-7476cf3f-fcc9-4902-a548-a12489856d8a",
  //... main part of the response body ...
  "request_breakdown": {
    "prompt_tokens": 6,
    "completion_tokens": 9,
    "cost": 4.8e-5,
    "prompt_messages": [
      {
        "role": "user",
        "content": "How are you doing today?"
      }
    ],
    "completion_message": {
      "content": " I'm doing well, thanks for asking!",
      "role": "assistant"
    },
    "model": "claude-2",
    "cached": false,
    "timestamp": "2024-02-20T01:23:39.329729Z",
    "status_code": 200,
    "stream": false,
    "latency": 1.8415491580963135,
    "scores": {},
    "category": "Questions",
    "metadata": {},
    "routing_time": 0.18612787732854486,
    "full_request": {
      "messages": [
        {
          "role": "user",
          "content": "How are you doing today?"
        }
      ],
      "model": "claude-2",
      "logprobs": true
    },
    "sentiment_score": 0
  }
}
```
```json Streaming Response
//... other chunks ...
// The following is the last chunk
{
  "id": "request_breakdown",
  "choices": [
    {
      "delta": { "content": null, "role": "assistant" },
      "finish_reason": "stop",
      "request_breakdown": {
        "prompt_tokens": 6,
        "completion_tokens": 9,
        "cost": 4.8e-5, //  In usd
        "prompt_messages": [
          {
            "role": "user",
            "content": "How are you doing today?"
          }
        ],
        "completion_message": {
          "content": " I'm doing well, thanks for asking!",
          "role": "assistant"
        },
        "model": "claude-2",
        "cached": false,
        "timestamp": "2024-02-20T01:23:39.329729Z",
        "status_code": 200,
        "stream": false,
        "latency": 1.8415491580963135, // in seconds
        "scores": {},
        "category": "Questions",
        "metadata": {},
        "routing_time": 0.18612787732854486, // in seconds
        "full_request": {
          "messages": [
            {
              "role": "user",
              "content": "How are you doing today?"
            }
          ],
          "model": "claude-2",
          "logprobs": true
        },
        "sentiment_score": 0
      },
      "index": 0,
      "message": { "content": null, "role": "assistant" }
    }
  ],
  "created": 1706100589,
  "model": "extra_parameter",
  "object": "chat.completion.chunk",
  "system_fingerprint": null,
  "usage": {}
}
```
    


## Evals parameters

- `positive_feedback` *boolean*: Whether the user liked the output. `True` means the user liked the output.


## Deprecated parameters


- `customer_api_keys` *object*: You can pass in a dictionary of your customer's API keys for specific models. If the router selects a model that is in the dictionary, it will attempt to use the customer's API key for calling the model before using your [integration API key](/documentation/admin/llm-provider-keys) or Respan's default API key.

```json
{
  "gpt-3.5-turbo": "your_customer_api_key",
  "gpt-4": "your_customer_api_key"
}
```


- `loadbalance_models` *array*: Balance the load of your requests between different models. See the [details of load balancing
  here.](/documentation/features/gateway/advanced-configuration#load-balancing)
<Note> This parameter will override the `model` parameter. </Note>
  
**Example**

```json
  {
    // ...other parameters...
    "loadbalance_models": [
        {
            "model": "claude-3-5-sonnet-20240620",
            "weight": 34,
            "credentials": { // Your own Anthropic API key, optional for team plan and above
                "api_key": "Your own Anthropic API key"
            }
        },
        {
            "model": "azure/gpt-35-turbo",
            "weight": 34,
            "credentials": { // Your own Azure credentials, optional for team plan and above
                "api_base": "Your own Azure api_base",
                "api_version": "Your own Azure api_version",
                "api_key": "Your own Azure api_key"
            }
        }
    ]
}
```


## Beta features

Opt-in to experimental features via the `X-Respan-Beta` request header. Send comma-separated feature flags:

```bash
curl -X POST https://api.respan.ai/api/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "X-Respan-Beta: token-breakdown-2026-03-26,env-scoped-integrations-2026-03-28" \
  -d '{"model": "gpt-4o", "messages": [{"role": "user", "content": "Hello"}]}'
```

| Flag | Description |
|------|-------------|
| `token-breakdown-2026-03-26` | Estimates per-part token breakdown and stores in `properties`: `{system_tokens, tools_tokens, user_message_tokens}`. Best-effort estimate using litellm token counter, scaled to match actual `prompt_tokens`. |
| `env-scoped-integrations-2026-03-28` | Switches credential lookup from org-wide to per-environment. Configure different provider API keys for prod, development, and test environments on the same Integration. Without this flag, existing org-wide behavior is unchanged. |


**Response header:** Every gateway response includes `X-Respan-Log-Id` with the span's unique ID for log correlation. Use this to retrieve the full log via the [Logs API](/api-reference/observe/logs/retrieve-span).

## Response

Below is an example response payload with the `usage` object. This helps you reconcile token accounting across providers and caching scenarios.

```json
{
  "id": "chatcmpl-e1b9665b-c354-41c5-bbe5-178bd0b69773",
  "object": "chat.completion",
  "created": 1761546960,
  "model": "claude-sonnet-4-5-20250929",
  "choices": [
    {
      "index": 0,
      "finish_reason": "stop",
      "message": {
        "role": "assistant",
        "content": "I'm doing well, thank you for asking! How can I help you today?"
      }
    }
  ],
  "usage": {
    "completion_tokens": 20,
    "prompt_tokens": 2619,
    "total_tokens": 2639,

    // Details mirrors OpenAI-style fields
    "completion_tokens_details": {
      "accepted_prediction_tokens": 0,
      "audio_tokens": 0,
      "reasoning_tokens": 0,
      "rejected_prediction_tokens": 0
    },

    // Where cached prompt tokens are reported
    "prompt_tokens_details": {
      "audio_tokens": 0,
      "cached_tokens": 2601,
      "cache_creation_tokens": 0
    },

    // Anthropic-style cache counters (present when applicable)
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 2601
  }
}
```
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
    messages: ["messages"],
    model: "model"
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

Create a model response using the OpenAI Responses API through the Respan gateway. Supports text and image inputs, text outputs, and stateful interactions.

<Warning>
This endpoint works exclusively with **OpenAI models** and cannot be used with models from other providers.
</Warning>

## How to pass Respan parameters

All [Respan parameters](/api-reference/develop/gateway/create-chat-completion#how-to-pass-respan-parameters) are supported. Pass them via the `X-Data-Respan-Params` header (base64-encoded JSON), since the Responses API body schema does not support extra top-level fields.

```python
from openai import OpenAI
from base64 import b64encode
import json

client = OpenAI(
    base_url="https://api.respan.ai/api/",
    api_key="YOUR_RESPAN_API_KEY",
)

respan_params = {
    "customer_identifier": "user_123",
    "metadata": {"feature": "responses-api"},
    "thread_identifier": "thread_abc",
}

respan_params_header = {
    "X-Data-Respan-Params": b64encode(json.dumps(respan_params).encode()).decode(),
}

response = client.responses.create(
    model="gpt-4o-mini",
    input="Tell me a joke about programming",
    extra_headers=respan_params_header,
)
print(response.output_text)
```

```typescript TypeScript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://api.respan.ai/api",
  apiKey: "YOUR_RESPAN_API_KEY",
});

const respanParams = {
  customer_identifier: "user_123",
  metadata: { feature: "responses-api" },
};

const respanParamsHeader = {
  "X-Data-Respan-Params": Buffer.from(JSON.stringify(respanParams)).toString("base64"),
};

const response = await client.responses.create(
  {
    model: "gpt-4o-mini",
    input: "Tell me a joke about programming",
  },
  { headers: respanParamsHeader }
);
console.log(response.output_text);
```

## With prompt management

Load a managed prompt and pass runtime variables:

```python
respan_params = {
    "prompt": {
        "prompt_id": "042f5f",
        "schema_version": 2,
        "variables": {"audience": "executive"},
        "patch": {"temperature": 0.1},
    },
}

respan_params_header = {
    "X-Data-Respan-Params": b64encode(json.dumps(respan_params).encode()).decode(),
}

response = client.responses.create(
    model="gpt-4o-mini",
    input=[{"role": "user", "content": "Summarize this text"}],
    extra_headers=respan_params_header,
)
```

## Streaming

```python
respan_params_header = {
    "X-Data-Respan-Params": b64encode(json.dumps(respan_params).encode()).decode(),
}

stream = client.responses.create(
    model="gpt-4o-mini",
    input="Tell me a joke about programming",
    stream=True,
    extra_headers=respan_params_header,
)

for event in stream:
    print(event)
```

## Supported features

All standard OpenAI Responses API parameters are passed through to OpenAI. Additionally, Respan provides:
- **Observability**: All requests are logged with full telemetry (latency, tokens, cost)
- **Customer tracking**: Tag requests with `customer_identifier` and `metadata`
- **Prompt management**: Load and render managed prompts via the `prompt` parameter
- **Thread grouping**: Group related requests with `thread_identifier`

For the full list of Respan parameters, see [Chat Completions Respan Parameters](/api-reference/develop/gateway/create-chat-completion#respan-parameters).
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
    model: "model",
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
<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">listFiles</a>() -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all files uploaded to your OpenAI account through Respan. This is useful for checking existing files before uploading new ones or for cleanup purposes.

<Note>
**Customer credentials required**: This endpoint requires your own OpenAI API key configured in Respan dashboard (Settings → Providers).
</Note>

## Response

Returns a list object containing file metadata for all uploaded files.


```json 200 OK
{
  "object": "list",
  "data": [
    {
      "id": "file-abc123",
      "object": "file",
      "bytes": 1024,
      "created_at": 1677610602,
      "filename": "batch_input.jsonl",
      "purpose": "batch"
    },
    {
      "id": "file-def456",
      "object": "file",
      "bytes": 2048,
      "created_at": 1677620702,
      "filename": "batch_input_2.jsonl",
      "purpose": "batch"
    }
  ]
}
```

```json 401 Unauthorized
{
  "error": "Authentication credentials were not provided."
}
```


```python Python


url = "https://api.respan.ai/api/files/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```typescript TypeScript
const url = 'https://api.respan.ai/api/files/';
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY'
};

const response = await fetch(url, {
    method: 'GET',
    headers: headers
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl https://api.respan.ai/api/files/ \
  -H "Authorization: Bearer YOUR_API_KEY"
```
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
await client.openAiBatch.listFiles();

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

**requestOptions:** `OpenAiBatchClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">uploadFile</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Upload a file for use with OpenAI Batch API. The uploaded file is stored on OpenAI's servers and can be used to create batch jobs for asynchronous LLM request processing.

<Note>
**Customer credentials required**: This endpoint requires your own OpenAI API key configured in Respan dashboard (Settings → Providers). Respan passes the request through to OpenAI's infrastructure.
</Note>

## Request body

The request must use `multipart/form-data` encoding.


- `file` *file* **required**: The file to upload. Must be a valid JSONL (JSON Lines) file for batch processing.
  
  
**Example JSONL format**

```jsonl
  {"custom_id": "request-1", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-4", "messages": [{"role": "user", "content": "Hello!"}]}}
  {"custom_id": "request-2", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gpt-3.5-turbo", "messages": [{"role": "user", "content": "How are you?"}]}}
  ```


- `purpose` *string* **required**: The intended purpose of the file. For batch jobs, use `"batch"`.
  
  **Supported values:**
  - `"batch"` - For use with the Batch API


## Response

Returns a file object with metadata about the uploaded file.


```json 200 OK
{
  "id": "file-abc123",
  "object": "file",
  "bytes": 1024,
  "created_at": 1677610602,
  "filename": "batch_input.jsonl",
  "purpose": "batch"
}
```

```json 400 Bad Request - No OpenAI Key
{
  "error": "OpenAI API key not configured"
}
```

```json 400 Bad Request - Invalid Purpose
{
  "error": {
    "message": "Invalid value for 'purpose': must be one of ['batch', ...]",
    "type": "invalid_request_error"
  }
}
```

```json 401 Unauthorized
{
  "error": "Authentication credentials were not provided."
}
```


```python Python


url = "https://api.respan.ai/api/files/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

with open("batch_input.jsonl", "rb") as f:
    files = {"file": f}
    data = {"purpose": "batch"}
    response = requests.post(url, headers=headers, files=files, data=data)

print(response.json())
```

```typescript TypeScript
const url = 'https://api.respan.ai/api/files/';
const formData = new FormData();
formData.append('file', fileInput.files[0]);
formData.append('purpose', 'batch');

const response = await fetch(url, {
    method: 'POST',
    headers: {
        'Authorization': 'Bearer YOUR_API_KEY'
    },
    body: formData
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl https://api.respan.ai/api/files/ \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -F "file=@batch_input.jsonl" \
  -F "purpose=batch"
```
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
    purpose: "purpose"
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

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">retrieveFile</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get information about a specific file by its ID. Returns metadata including filename, size, creation time, and purpose.

<Note>
**Customer credentials required**: This endpoint requires your own OpenAI API key configured in Respan dashboard (Settings → Providers).
</Note>

## Path parameters


- `file_id` *string* **required**: The unique identifier of the file to retrieve. Format: `file-xxxxx`
  
  
**Example**

```
  file-abc123
  ```


## Response

Returns the file object with metadata.


```json 200 OK
{
  "id": "file-abc123",
  "object": "file",
  "bytes": 1024,
  "created_at": 1677610602,
  "filename": "batch_input.jsonl",
  "purpose": "batch"
}
```

```json 404 Not Found
{
  "error": {
    "message": "No such file: file-abc123",
    "type": "invalid_request_error"
  }
}
```

```json 401 Unauthorized
{
  "error": "Authentication credentials were not provided."
}
```


```python Python


file_id = "file-abc123"
url = f"https://api.respan.ai/api/files/{file_id}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```typescript TypeScript
const fileId = 'file-abc123';
const url = `https://api.respan.ai/api/files/${fileId}/`;
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY'
};

const response = await fetch(url, {
    method: 'GET',
    headers: headers
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl https://api.respan.ai/api/files/file-abc123/ \
  -H "Authorization: Bearer YOUR_API_KEY"
```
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

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">deleteFile</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a file from OpenAI's storage. This is useful for cleanup and managing storage costs.

<Note>
**Important**: Deleting a file is permanent and cannot be undone. Make sure you no longer need the file or have downloaded its contents before deletion.
</Note>

<Note>
**Customer credentials required**: This endpoint requires your own OpenAI API key configured in Respan dashboard (Settings → Providers).
</Note>

## Path parameters


- `file_id` *string* **required**: The unique identifier of the file to delete. Format: `file-xxxxx`
  
  
**Example**

```
  file-abc123
  ```


## Response

Returns a confirmation object indicating the file was deleted.


```json 200 OK
{
  "id": "file-abc123",
  "object": "file",
  "deleted": true
}
```

```json 404 Not Found
{
  "error": {
    "message": "No such file: file-abc123",
    "type": "invalid_request_error"
  }
}
```

```json 401 Unauthorized
{
  "error": "Authentication credentials were not provided."
}
```


```python Python


file_id = "file-abc123"
url = f"https://api.respan.ai/api/files/{file_id}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.delete(url, headers=headers)
print(response.json())
```

```typescript TypeScript
const fileId = 'file-abc123';
const url = `https://api.respan.ai/api/files/${fileId}/`;
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY'
};

const response = await fetch(url, {
    method: 'DELETE',
    headers: headers
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl -X DELETE https://api.respan.ai/api/files/file-abc123/ \
  -H "Authorization: Bearer YOUR_API_KEY"
```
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

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">retrieveFileContent</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Download the raw contents of a file. This is particularly useful for downloading batch output files after a batch job completes.

<Note>
**Customer credentials required**: This endpoint requires your own OpenAI API key configured in Respan dashboard (Settings → Providers).
</Note>

## Path parameters


- `file_id` *string* **required**: The unique identifier of the file whose content you want to download. Format: `file-xxxxx`
  
  
**Example**

```
  file-xyz789
  ```


## Response

Returns the raw file content. For JSONL files, each line is a separate JSON object.


**Example batch output file content**

```jsonl
{"id": "batch_req_abc123", "custom_id": "request-1", "response": {"status_code": 200, "request_id": "req_xyz", "body": {"id": "chatcmpl-abc", "object": "chat.completion", "created": 1711471533, "model": "gpt-4", "usage": {"prompt_tokens": 10, "completion_tokens": 50, "total_tokens": 60}, "choices": [{"index": 0, "message": {"role": "assistant", "content": "Hello! How can I assist you today?"}}]}}, "error": null}
{"id": "batch_req_def456", "custom_id": "request-2", "response": {"status_code": 200, "request_id": "req_uvw", "body": {"id": "chatcmpl-def", "object": "chat.completion", "created": 1711471534, "model": "gpt-3.5-turbo", "usage": {"prompt_tokens": 8, "completion_tokens": 40, "total_tokens": 48}, "choices": [{"index": 0, "message": {"role": "assistant", "content": "I'm doing well, thank you!"}}]}}, "error": null}
```


```json 404 Not Found
{
  "error": {
    "message": "No such file: file-xyz789",
    "type": "invalid_request_error"
  }
}
```

```json 401 Unauthorized
{
  "error": "Authentication credentials were not provided."
}
```


```python Python


file_id = "file-xyz789"
url = f"https://api.respan.ai/api/files/{file_id}/content/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)

# Save to file
with open("batch_output.jsonl", "wb") as f:
    f.write(response.content)

print("File downloaded successfully")
```

```typescript TypeScript
const fileId = 'file-xyz789';
const url = `https://api.respan.ai/api/files/${fileId}/content/`;
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY'
};

const response = await fetch(url, {
    method: 'GET',
    headers: headers
});

const content = await response.text();
console.log(content);
```

```bash cURL
curl https://api.respan.ai/api/files/file-xyz789/content/ \
  -H "Authorization: Bearer YOUR_API_KEY" \
  --output batch_output.jsonl
```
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

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">listBatches</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a list of all batch jobs for your organization. Use this to monitor the status of multiple batches or find specific batch IDs.

<Note>
**Customer credentials required**: This endpoint requires your own OpenAI API key configured in Respan dashboard (Settings → Providers).
</Note>

## Respan parameters

You can pass Respan tracking parameters via the `X-Data-Respan-Params` header:

```bash
-H "X-Data-Respan-Params: {\"customer_identifier\": \"user123\"}"
```

## Query parameters


- `limit` *integer*: Maximum number of batches to return.
  
  
**Example**

```
  ?limit=10
  ```


- `after` *string*: Cursor for pagination. Use the `last_id` from a previous response to get the next page.
  
  
**Example**

```
  ?after=batch_def456
  ```


## Response

Returns a list object containing batch metadata.


```json 200 OK
{
  "object": "list",
  "data": [
    {
      "id": "batch_abc123",
      "object": "batch",
      "endpoint": "/v1/chat/completions",
      "status": "completed",
      "created_at": 1711471533,
      "completed_at": 1711493163,
      "request_counts": {
        "total": 100,
        "completed": 95,
        "failed": 5
      }
    },
    {
      "id": "batch_def456",
      "object": "batch",
      "endpoint": "/v1/chat/completions",
      "status": "in_progress",
      "created_at": 1711475163,
      "request_counts": {
        "total": 50,
        "completed": 23,
        "failed": 0
      }
    }
  ],
  "first_id": "batch_abc123",
  "last_id": "batch_def456",
  "has_more": false
}
```

```json 401 Unauthorized
{
  "error": "Authentication credentials were not provided."
}
```


```python Python


url = "https://api.respan.ai/api/v1/batches/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "X-Data-Respan-Params": json.dumps({
        "customer_identifier": "user123"
    })
}
params = {"limit": 10}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

```typescript TypeScript
const url = 'https://api.respan.ai/api/v1/batches/?limit=10';
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY',
    'X-Data-Respan-Params': JSON.stringify({
        customer_identifier: 'user123'
    })
};

const response = await fetch(url, {
    method: 'GET',
    headers: headers
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl "https://api.respan.ai/api/v1/batches/?limit=10" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "X-Data-Respan-Params: {\"customer_identifier\": \"user123\"}"
```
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
await client.openAiBatch.listBatches();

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

Create a new batch job for asynchronous processing of multiple LLM requests. Batch processing offers 50% cost savings compared to synchronous API calls, with results delivered within 24 hours.

<Note>
**Prerequisites**: You must first upload an input file using the [Files API](/api-reference/develop/open-ai-batch/files/upload) before creating a batch.
</Note>

<Note>
**Customer credentials required**: This endpoint requires your own OpenAI API key configured in Respan dashboard (Settings → Providers). Respan credits cannot be used for batch processing.
</Note>

## Respan parameters

You can pass Respan tracking parameters via the `X-Data-Respan-Params` header:

```bash
-H "X-Data-Respan-Params: {\"customer_identifier\": \"user123\", \"environment\": \"production\"}"
```

**Supported parameters:**
- `customer_identifier` - User/customer identifier for tracking
- `environment` - Environment label (e.g., "production", "staging")
- `custom_identifier` - Custom identifier for your use case
- `thread_identifier` - Thread/conversation identifier
- `metadata` - Additional key-value metadata

## Request body


- `input_file_id` *string* **required**: ID of the uploaded JSONL file containing batch requests. Get this from the [upload file](/api-reference/develop/open-ai-batch/files/upload) endpoint.
  
  
**Example**

```json
  "input_file_id": "file-abc123"
  ```


- `endpoint` *string* **required**: The API endpoint to be used for all requests in the batch.
  
  **Supported values:**
  - `"/v1/chat/completions"` - For chat completion requests
  
  
**Example**

```json
  "endpoint": "/v1/chat/completions"
  ```


- `completion_window` *string* **required**: Time frame for batch processing completion.
  
  **Supported values:**
  - `"24h"` - 24-hour completion window (only supported value)
  
  
**Example**

```json
  "completion_window": "24h"
  ```


- `metadata` *object*: Optional custom key-value pairs for tracking and organization.
  
  
**Example**

```json
  {
    "metadata": {
      "description": "Customer analysis batch",
      "version": "v2.0"
    }
  }
  ```


## Response

Returns a batch object with status information. The batch starts in `validating` status and progresses through various states until completion.

**Status values:**
- `validating` - Input file is being validated
- `failed` - Validation failed
- `in_progress` - Batch is processing
- `finalizing` - Batch processing complete, output file being created
- `completed` - Batch successfully completed
- `expired` - Batch expired before completion
- `cancelling` - Cancellation in progress
- `cancelled` - Batch was cancelled


```json 200 OK
{
  "id": "batch_abc123",
  "object": "batch",
  "endpoint": "/v1/chat/completions",
  "errors": null,
  "input_file_id": "file-abc123",
  "completion_window": "24h",
  "status": "validating",
  "output_file_id": null,
  "error_file_id": null,
  "created_at": 1711471533,
  "in_progress_at": null,
  "expires_at": 1711557933,
  "finalizing_at": null,
  "completed_at": null,
  "failed_at": null,
  "expired_at": null,
  "cancelling_at": null,
  "cancelled_at": null,
  "request_counts": {
    "total": 100,
    "completed": 0,
    "failed": 0
  },
  "metadata": {
    "description": "Customer analysis batch"
  }
}
```

```json 400 Bad Request
{
  "error": {
    "message": "Invalid input_file_id",
    "type": "invalid_request_error",
    "param": "input_file_id",
    "code": null
  }
}
```

```json 402 Payment Required
{
  "error": "Please add your OpenAI API key to use the Batch API"
}
```

```json 401 Unauthorized
{
  "error": "Authentication credentials were not provided."
}
```


```python Python


url = "https://api.respan.ai/api/v1/batches/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json",
    "X-Data-Respan-Params": json.dumps({
        "customer_identifier": "user123",
        "environment": "production"
    })
}
payload = {
    "input_file_id": "file-abc123",
    "endpoint": "/v1/chat/completions",
    "completion_window": "24h",
    "metadata": {
        "description": "Customer analysis batch"
    }
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

```typescript TypeScript
const url = 'https://api.respan.ai/api/v1/batches/';
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY',
    'Content-Type': 'application/json',
    'X-Data-Respan-Params': JSON.stringify({
        customer_identifier: 'user123',
        environment: 'production'
    })
};

const payload = {
    input_file_id: 'file-abc123',
    endpoint: '/v1/chat/completions',
    completion_window: '24h',
    metadata: {
        description: 'Customer analysis batch'
    }
};

const response = await fetch(url, {
    method: 'POST',
    headers: headers,
    body: JSON.stringify(payload)
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl https://api.respan.ai/api/v1/batches/ \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "X-Data-Respan-Params: {\"customer_identifier\": \"user123\", \"environment\": \"production\"}" \
  -d '{
    "input_file_id": "file-abc123",
    "endpoint": "/v1/chat/completions",
    "completion_window": "24h"
  }'
```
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
    input_file_id: "input_file_id",
    endpoint: "endpoint",
    completion_window: "completion_window"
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

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">retrieveBatch</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the status and details of a specific batch job. Use this to monitor batch progress and get the output file ID when the batch completes.

<Note>
**Customer credentials required**: This endpoint requires your own OpenAI API key configured in Respan dashboard (Settings → Providers).
</Note>

## Respan parameters

You can pass Respan tracking parameters via the `X-Data-Respan-Params` header:

```bash
-H "X-Data-Respan-Params: {\"customer_identifier\": \"user123\"}"
```

## Path parameters


- `batch_id` *string* **required**: The unique identifier of the batch to retrieve. Format: `batch_xxxxx`
  
  
**Example**

```
  batch_abc123
  ```


## Response

Returns a batch object with complete status information.

**Key fields:**
- `status` - Current batch status (see [create batch](/api-reference/develop/open-ai-batch/batches/create) for status values)
- `output_file_id` - ID of the output file when batch completes (use with [retrieve file content](/api-reference/develop/open-ai-batch/files/content))
- `error_file_id` - ID of the error file if any requests failed
- `request_counts` - Progress tracking with total, completed, and failed counts


```json 200 OK
{
  "id": "batch_abc123",
  "object": "batch",
  "endpoint": "/v1/chat/completions",
  "errors": null,
  "input_file_id": "file-abc123",
  "completion_window": "24h",
  "status": "completed",
  "output_file_id": "file-xyz789",
  "error_file_id": null,
  "created_at": 1711471533,
  "in_progress_at": 1711471538,
  "expires_at": 1711557933,
  "finalizing_at": 1711493133,
  "completed_at": 1711493163,
  "failed_at": null,
  "expired_at": null,
  "cancelling_at": null,
  "cancelled_at": null,
  "request_counts": {
    "total": 100,
    "completed": 95,
    "failed": 5
  },
  "metadata": {
    "description": "Customer analysis batch"
  }
}
```

```json 404 Not Found
{
  "error": {
    "message": "No such batch: batch_abc123",
    "type": "invalid_request_error"
  }
}
```

```json 401 Unauthorized
{
  "error": "Authentication credentials were not provided."
}
```


```python Python


batch_id = "batch_abc123"
url = f"https://api.respan.ai/api/v1/batches/{batch_id}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "X-Data-Respan-Params": json.dumps({
        "customer_identifier": "user123"
    })
}

response = requests.get(url, headers=headers)
batch = response.json()

print(f"Status: {batch['status']}")
if batch['status'] == 'completed':
    print(f"Output file: {batch['output_file_id']}")
```

```typescript TypeScript
const batchId = 'batch_abc123';
const url = `https://api.respan.ai/api/v1/batches/${batchId}/`;
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY',
    'X-Data-Respan-Params': JSON.stringify({
        customer_identifier: 'user123'
    })
};

const response = await fetch(url, {
    method: 'GET',
    headers: headers
});

const data = await response.json();
console.log(`Status: ${data.status}`);
```

```bash cURL
curl https://api.respan.ai/api/v1/batches/batch_abc123/ \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "X-Data-Respan-Params: {\"customer_identifier\": \"user123\"}"
```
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

<details><summary><code>client.openAiBatch.<a href="/src/api/resources/openAiBatch/client/Client.ts">cancelBatch</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel a batch job that is currently in progress. Cancellation is not immediate - the batch status will transition from `cancelling` to `cancelled` once the operation completes.

<Note>
**Important**: Cancellation cannot be undone. Completed requests in the batch will still be billed, and you won't get results for incomplete requests.
</Note>

<Note>
**Customer credentials required**: This endpoint requires your own OpenAI API key configured in Respan dashboard (Settings → Providers).
</Note>

## Respan parameters

You can pass Respan tracking parameters via the `X-Data-Respan-Params` header:

```bash
-H "X-Data-Respan-Params: {\"customer_identifier\": \"user123\"}"
```

## Path parameters


- `batch_id` *string* **required**: The unique identifier of the batch to cancel. Format: `batch_xxxxx`
  
  
**Example**

```
  batch_abc123
  ```


## Response

Returns the batch object with `cancelling` status. Poll the [retrieve batch](/api-reference/develop/open-ai-batch/batches/get) endpoint to check when cancellation completes.


```json 200 OK
{
  "id": "batch_abc123",
  "object": "batch",
  "endpoint": "/v1/chat/completions",
  "errors": null,
  "input_file_id": "file-abc123",
  "completion_window": "24h",
  "status": "cancelling",
  "output_file_id": null,
  "error_file_id": null,
  "created_at": 1711471533,
  "in_progress_at": 1711471538,
  "expires_at": 1711557933,
  "finalizing_at": null,
  "completed_at": null,
  "failed_at": null,
  "expired_at": null,
  "cancelling_at": 1711475163,
  "cancelled_at": null,
  "request_counts": {
    "total": 100,
    "completed": 23,
    "failed": 1
  },
  "metadata": {}
}
```

```json 404 Not Found
{
  "error": {
    "message": "No such batch: batch_abc123",
    "type": "invalid_request_error"
  }
}
```

```json 400 Bad Request
{
  "error": {
    "message": "Batch is already completed and cannot be cancelled",
    "type": "invalid_request_error"
  }
}
```

```json 401 Unauthorized
{
  "error": "Authentication credentials were not provided."
}
```


```python Python


batch_id = "batch_abc123"
url = f"https://api.respan.ai/api/v1/batches/{batch_id}/cancel/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "X-Data-Respan-Params": json.dumps({
        "customer_identifier": "user123"
    })
}

response = requests.post(url, headers=headers)
print(response.json())
```

```typescript TypeScript
const batchId = 'batch_abc123';
const url = `https://api.respan.ai/api/v1/batches/${batchId}/cancel/`;
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY',
    'X-Data-Respan-Params': JSON.stringify({
        customer_identifier: 'user123'
    })
};

const response = await fetch(url, {
    method: 'POST',
    headers: headers
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl -X POST https://api.respan.ai/api/v1/batches/batch_abc123/cancel/ \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "X-Data-Respan-Params: {\"customer_identifier\": \"user123\"}"
```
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

You could use Respan's unified LLM API to call Embeddings model to turn text into numbers, unlocking use cases like search.

Respan now supports `text-embedding-3-large`, `text-embedding-3-small`, and `text-embedding-ada-002` models from OpenAI.

| Model    | Description                           |  Output Dimension                     |
| -------- | ------------------------------------- | ------------------------------------- |
|`text-embedding-3-large`   | Most capable embedding model for both english and non-english tasks| 3,072|
|`text-embedding-3-small`   |Increased performance over 2nd generation ada embedding model | 1,536|
|`text-embedding-ada-002`   |Most capable 2nd generation embedding model, replacing 16 first generation models | 1,536|


## Integration steps:


Go to [OpenAI API plaform](https://platform.openai.com/api-keys) to get your OpenAI API key.


You should add your OpenAI's API key on [Respan credentials page](https://platform.respan.ai/platform/api/providers).
<img height="200" width="500"  src="https://keywordsai-static.s3.us-east-1.amazonaws.com/docs/settings/providers.jpg"/>


```Python OpenAI Python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.respan.ai/api/",
    api_key="YOUR_RESPAN_API_KEY",
)

response = client.embeddings.create(
    model="text-embedding-3-small", # or "text-embedding-3-large" or "text-embedding-ada-002"
    input="Your text string goes here",
    extra_body={"customer_identifier": "customer_11"}  # All Respan parameters are supported
)
```

```TypeScript OpenAI TypeScript


const openai = new OpenAI({
  baseURL: "https://api.respan.ai/api/",
  apiKey: "YOUR_RESPAN_API_KEY",
});

const embedding = await openai.embeddings.create({
  model: "text-embedding-3-small",
  input: "Your text string goes here",
  encoding_format: "float",
  extra_body: { customer_identifier: "customer_11" } // All Respan parameters are supported
});

```


## OpenAI parameters 

- `model` *string* **required**: ID of the model to use. Supported models are `text-embedding-3-large`, `text-embedding-3-small`, and `text-embedding-ada-002`.


- `input` *string or array* **required**: nput text to embed, encoded as a string or array of tokens. To embed multiple inputs in a single request, pass an array of strings or array of token arrays. The input must not exceed the max input tokens for the model (8192 tokens for text-embedding-ada-002), cannot be an empty string, and any array must be 2048 dimensions or less.


- `encoding_format` *string*: The format to return the embeddings in. Can be either `float` or `base64`.


- `dimensions` *integer*: The number of dimensions the resulting output embeddings should have. Only supported in `text-embedding-3` and later models.


## Respan parameters
See how to make a standard Respan API call in the [Quick Start](/documentation/features/gateway/gateway-quickstart) guide.
### Generation parameters


- `customer_credentials` *object*: You can pass in your customer's credentials for [supported providers](/integrations/overview/overview) and use their credits when our proxy is calling models from those providers. <br/>See details [here](/documentation/admin/llm-provider-keys)

**Example**

```json
"customer_credentials": {

  "openai": {
    "api_key": "YOUR_OPENAI_API_KEY",
  }
}
```


- `disable_log` *boolean*: When set to true, only the request and [performance
  metrics](/documentation/features/monitoring/metrics) will be recorded, input
  and output messages will be omitted from the log.


### Observability parameters


- `metadata` *dict*: You can add any key-value pair to this metadata field for your reference. Check the [details of metadata here.](/documentation/features/tracing/spans/span-fields-parameters#custom-properties)

Contact team@respan.ai if you need extra parameter support for your use case.


**Example**

```json
{
  "my_value_key": "my_value"
}
```


- `customer_identifier` *string*: Use this as a tag to identify the user associated with the API call. See the [details of customer identifier here.](/documentation/features/user-analytics/customer-identifier)
  
**Example**

```json
{
    //...other_params,
    "customer_identifier": "user_123"
}
```


- `customer_email` *string*: This is the email address of the user associated with the API call. You can add your corresponding user's email address to the request.
  
  You could also edit customer's emails on the platform. Check the [details of user editing here.](/api-reference/observe/users/update-user)
    
**Example**

```json
{
    //...other_params,
    "customer_email": "hendrix@respan.ai"
}
```


- `thread_identifier` *string*: See spans as a conversation thread. Pass all spans with the same `thread_identifier` to see them in the same thread.
    
**Example**

```json
{
    //...other_params,
    "thread_identifier": "test_thread"
}
```


- `request_breakdown` *boolean*: Adding this returns the summarization of the response in the response body. If streaming is on, the metrics will be streamed as the last chunk.

  
**Properties**


```json Regular Response
{
  "id": "chatcmpl-7476cf3f-fcc9-4902-a548-a12489856d8a",
  //... main part of the response body ...
  "request_breakdown": {
    "prompt_tokens": 6,
    "completion_tokens": 9,
    "cost": 4.8e-5,
    "prompt_messages": [
      {
        "role": "user",
        "content": "How are you doing today?"
      }
    ],
    "completion_message": {
      "content": " I'm doing well, thanks for asking!",
      "role": "assistant"
    },
    "model": "claude-2",
    "cached": false,
    "timestamp": "2024-02-20T01:23:39.329729Z",
    "status_code": 200,
    "stream": false,
    "latency": 1.8415491580963135,
    "scores": {},
    "category": "Questions",
    "metadata": {},
    "routing_time": 0.18612787732854486,
    "full_request": {
      "messages": [
        {
          "role": "user",
          "content": "How are you doing today?"
        }
      ],
      "model": "claude-2",
      "logprobs": true
    },
    "sentiment_score": 0
  }
}
```
```json Streaming Response
//... other chunks ...
// The following is the last chunk
{
  "id": "request_breakdown",
  "choices": [
    {
      "delta": { "content": null, "role": "assistant" },
      "finish_reason": "stop",
      "request_breakdown": {
        "prompt_tokens": 6,
        "completion_tokens": 9,
        "cost": 4.8e-5, //  In usd
        "prompt_messages": [
          {
            "role": "user",
            "content": "How are you doing today?"
          }
        ],
        "completion_message": {
          "content": " I'm doing well, thanks for asking!",
          "role": "assistant"
        },
        "model": "claude-2",
        "cached": false,
        "timestamp": "2024-02-20T01:23:39.329729Z",
        "status_code": 200,
        "stream": false,
        "latency": 1.8415491580963135, // in seconds
        "scores": {},
        "category": "Questions",
        "metadata": {},
        "routing_time": 0.18612787732854486, // in seconds
        "full_request": {
          "messages": [
            {
              "role": "user",
              "content": "How are you doing today?"
            }
          ],
          "model": "claude-2",
          "logprobs": true
        },
        "sentiment_score": 0
      },
      "index": 0,
      "message": { "content": null, "role": "assistant" }
    }
  ],
  "created": 1706100589,
  "model": "extra_parameter",
  "object": "chat.completion.chunk",
  "system_fingerprint": null,
  "usage": {}
}
```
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
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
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

You could use Respan's unified LLM API to call Speech-to-text model to turn audio into text.

Respan now supports `whisper-1` from OpenAI.


## Integration steps:


Go to [OpenAI API plaform](https://platform.openai.com/api-keys) to get your OpenAI API key.


You should add your OpenAI's API key on [Respan credentials page](https://platform.respan.ai/platform/api/providers).
<img height="200" width="500"  src="https://keywordsai-static.s3.us-east-1.amazonaws.com/docs/settings/providers.jpg"/>


```Python OpenAI Python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.respan.ai/api/",
    api_key="YOUR_RESPAN_API_KEY",
)

audio_file= open("/path/to/file/audio.mp3", "rb")

response = client.audio.transcriptions.create(
    model="whisper-1",
    file=audio_file,
    extra_body={"customer_identifier": "customer_11"}  # All Respan parameters are supported
)
``` 

```TypeScript OpenAI TypeScript


const openai = new OpenAI({
  baseURL: "https://api.respan.ai/api/",
  apiKey: "YOUR_RESPAN_API_KEY",
});

const transcription = await openai.audio.transcriptions.create({
  model: "whisper-1",
  file: fs.createReadStream("/path/to/file/audio.mp3"),
  extra_body: { customer_identifier: "customer_11" } // All Respan parameters are supported
});

```
```python Python

def demo_call(input, 
              model="whisper-1",
              token="YOUR_RESPAN_API_KEY",
              ):
    headers = {
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {token}',
    }

    data = {
        'model': model,
        'file': input,
        'customer_identifier': "customer_11"
    }

    response = requests.post('https://api.respan.ai/api/audio/transcription', headers=headers, json=data)
    return response

audio_file= open("/path/to/file/audio.mp3", "rb")
print(demo_call(audio_file).json())
```
```TypeScript TypeScript
// Define the function with TypeScript
fetch('https://api.respan.ai/api/audio/transcription', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
  },
    body: JSON.stringify({
        model: 'whisper-1',
        file: fs.createReadStream("/path/to/file/audio.mp3"),
        customer_identifier: "customer_11"
    })
})
.then(response => response.json())
.then(data => console.log(data));
```


## OpenAI parameters 

- `file` *file* **required**: The audio file object (not file name) translate, in one of these formats: flac, mp3, mp4, mpeg, mpga, m4a, ogg, wav, or webm.


- `model` *string* **required**: ID of the model to use. Only `whisper-1` is currently available.


- `language` *string*: The language of the input audio. Supplying the input language in [ISO-639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) format will improve accuracy and latency.


- `prompt` *string*: An optional text to guide the model's style or continue a previous audio segment. The [prompt](https://platform.openai.com/docs/guides/speech-to-text/prompting) should match the audio language.


- `response_format` *string*: The format of the transcript output, in one of these options: `json`, `text`, `srt`, `verbose_json`, or `vtt`.


- `temperature` *number*: The format of the transcript output, in one of these options: `json`, `text`, `srt`, `verbose_json`, or `vtt`.


- `timestamp_granularities` *array*: The timestamp granularities to populate for this transcription. response_format must be set verbose_json to use timestamp granularities. Either or both of these options are supported: `word`, or `segment`. Note: There is no additional latency for segment timestamps, but generating word timestamps incurs additional latency.


## Respan parameters
See how to make a standard Respan API call in the [Quick Start](/documentation/features/gateway/gateway-quickstart) guide.
### Generation parameters


- `customer_credentials` *object*: You can pass in your customer's credentials for [supported providers](/integrations/overview/overview) and use their credits when our proxy is calling models from those providers. <br/>See details [here](/documentation/admin/llm-provider-keys)

**Example**

```json
"customer_credentials": {

  "openai": {
    "api_key": "YOUR_OPENAI_API_KEY",
  }
}
```


- `disable_log` *boolean*: When set to true, only the request and [performance
  metrics](/documentation/features/monitoring/metrics) will be recorded, input
  and output messages will be omitted from the log.


### Observability parameters


- `metadata` *dict*: You can add any key-value pair to this metadata field for your reference. Check the [details of metadata here.](/documentation/features/tracing/spans/span-fields-parameters#custom-properties)

Contact team@respan.ai if you need extra parameter support for your use case.


**Example**

```json
{
  "my_value_key": "my_value"
}
```


- `customer_identifier` *string*: Use this as a tag to identify the user associated with the API call. See the [details of customer identifier here.](/documentation/features/user-analytics/customer-identifier)
  
**Example**

```json
{
    //...other_params,
    "customer_identifier": "user_123"
}
```


- `customer_email` *string*: This is the email address of the user associated with the API call. You can add your corresponding user's email address to the request.
  
  You could also edit customer's emails on the platform. Check the [details of user editing here.](/api-reference/observe/users/update-user)
    
**Example**

```json
{
    //...other_params,
    "customer_email": "hendrix@respan.ai"
}
```


- `thread_identifier` *string*: See spans as a conversation thread. Pass all spans with the same `thread_identifier` to see them in the same thread.
    
**Example**

```json
{
    //...other_params,
    "thread_identifier": "test_thread"
}
```


- `request_breakdown` *boolean*: Adding this returns the summarization of the response in the response body. If streaming is on, the metrics will be streamed as the last chunk.

  
**Properties**


```json Regular Response
{
  "id": "chatcmpl-7476cf3f-fcc9-4902-a548-a12489856d8a",
  //... main part of the response body ...
  "request_breakdown": {
    "prompt_tokens": 6,
    "completion_tokens": 9,
    "cost": 4.8e-5,
    "prompt_messages": [
      {
        "role": "user",
        "content": "How are you doing today?"
      }
    ],
    "completion_message": {
      "content": " I'm doing well, thanks for asking!",
      "role": "assistant"
    },
    "model": "claude-2",
    "cached": false,
    "timestamp": "2024-02-20T01:23:39.329729Z",
    "status_code": 200,
    "stream": false,
    "latency": 1.8415491580963135,
    "scores": {},
    "category": "Questions",
    "metadata": {},
    "routing_time": 0.18612787732854486,
    "full_request": {
      "messages": [
        {
          "role": "user",
          "content": "How are you doing today?"
        }
      ],
      "model": "claude-2",
      "logprobs": true
    },
    "sentiment_score": 0
  }
}
```
```json Streaming Response
//... other chunks ...
// The following is the last chunk
{
  "id": "request_breakdown",
  "choices": [
    {
      "delta": { "content": null, "role": "assistant" },
      "finish_reason": "stop",
      "request_breakdown": {
        "prompt_tokens": 6,
        "completion_tokens": 9,
        "cost": 4.8e-5, //  In usd
        "prompt_messages": [
          {
            "role": "user",
            "content": "How are you doing today?"
          }
        ],
        "completion_message": {
          "content": " I'm doing well, thanks for asking!",
          "role": "assistant"
        },
        "model": "claude-2",
        "cached": false,
        "timestamp": "2024-02-20T01:23:39.329729Z",
        "status_code": 200,
        "stream": false,
        "latency": 1.8415491580963135, // in seconds
        "scores": {},
        "category": "Questions",
        "metadata": {},
        "routing_time": 0.18612787732854486, // in seconds
        "full_request": {
          "messages": [
            {
              "role": "user",
              "content": "How are you doing today?"
            }
          ],
          "model": "claude-2",
          "logprobs": true
        },
        "sentiment_score": 0
      },
      "index": 0,
      "message": { "content": null, "role": "assistant" }
    }
  ],
  "created": 1706100589,
  "model": "extra_parameter",
  "object": "chat.completion.chunk",
  "system_fingerprint": null,
  "usage": {}
}
```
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
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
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

<details><summary><code>client.multimodal.<a href="/src/api/resources/multimodal/client/Client.ts">textToSpeech</a>({ ...params }) -> Respan.TextToSpeechResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

You could use Respan's unified LLM API to call Text-to-speech model to turn text into lifelike spoken audio.

Respan now supports `tts-1` and `tts-1-hd` models from OpenAI.

| Model    | Description                           |
| -------- | ------------------------------------- |
|`tts-1`   | OpenAI latest text to speech model, optimized for speed.                |
|`tts-1-hd`      |OpenAI latest text to speech model, optimized for quality. |


## Integration steps:


Go to [OpenAI API plaform](https://platform.openai.com/api-keys) to get your OpenAI API key.


You should add your OpenAI's API key on [Respan credentials page](https://platform.respan.ai/platform/api/providers).
<img height="200" width="500"  src="https://keywordsai-static.s3.us-east-1.amazonaws.com/docs/settings/providers.jpg"/>


```Python OpenAI Python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.respan.ai/api/",
    api_key="YOUR_RESPAN_API_KEY",
)

response = client.audio.speech.create(
    model="tts-1", # or "tts-1-hd"
    voice="alloy",
    input="Today is a wonderful day to build something people love!",
    extra_body={"customer_identifier": "customer_11"}  # All Respan parameters are supported
)
```

```TypeScript OpenAI TypeScript

const speechFile = path.resolve("./speech.mp3");

const openai = new OpenAI({
  baseURL: "https://api.respan.ai/api/",
  apiKey: "YOUR_RESPAN_API_KEY",
});

const mp3 = await openai.audio.speech.create({
  model: "tts-1", // or "tts-1-hd"
  voice: "alloy",
  input: "Today is a wonderful day to build something people love!",
  extra_body: { customer_identifier: "customer_11" } // All Respan parameters are supported
});

```
```python Python

def demo_call(input, 
              model="tts-1",
              voice="alloy",
              token="YOUR_RESPAN_API_KEY",
              ):
    headers = {
        'Content-Type': 'application/json',
        'Authorization': f'Bearer {token}',
    }

    data = {
        'model': model,
        'input': input,
        'voice': voice,
        'customer_identifier': "customer_11"
    }

    response = requests.post('https://api.respan.ai/api/audio/speech', headers=headers, json=data)
    return response

messages = "Today is a wonderful day to build something people love!"
print(demo_call(messages).json())
```
```TypeScript TypeScript
// Define the function with TypeScript
fetch('https://api.respan.ai/api/audio/speech', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
  },
    body: JSON.stringify({
        model: 'tts-1',
        input: "Today is a wonderful day to build something people love!"
        voice: "alloy",
        customer_identifier: "customer_11"
    })
})
.then(response => response.json())
.then(data => console.log(data));
```


## OpenAI parameters 

- `model` *string* **required**: The model to use. It should be one of `tts-1` or `tts-1-hd`.


- `input` *string* **required**: The text to generate audio for. The maximum length is 4096 characters.


- `voice` *string* **required**: The voice to use when generating the audio. Supported voices are `alloy`, `echo`, `fable`, `onyx`, `nova`, and `shimmer`. Previews of the voices are available in the OpenAI's [Text to speech guide.](https://platform.openai.com/docs/guides/text-to-speech/voice-options)


- `response_format` *string*: The format to audio in. Supported formats are `mp3`, `opus`, `aac`, `flac`, `wav`, and `pcm`.


- `speed` *Number*: The speed of the generated audio. Select a value from 0.25 to 4.0. 1.0 is the default.


## Respan parameters
See how to make a standard Respan API call in the [Quick Start](/documentation/features/gateway/gateway-quickstart) guide.
### Generation parameters


- `customer_credentials` *object*: You can pass in your customer's credentials for [supported providers](/integrations/overview/overview) and use their credits when our proxy is calling models from those providers. <br/>See details [here](/documentation/admin/llm-provider-keys)

**Example**

```json
"customer_credentials": {

  "openai": {
    "api_key": "YOUR_OPENAI_API_KEY",
  }
}
```


- `disable_log` *boolean*: When set to true, only the request and [performance
  metrics](/documentation/features/monitoring/metrics) will be recorded, input
  and output messages will be omitted from the log.


### Observability parameters


- `metadata` *dict*: You can add any key-value pair to this metadata field for your reference. Check the [details of metadata here.](/documentation/features/tracing/spans/span-fields-parameters#custom-properties)

Contact team@respan.ai if you need extra parameter support for your use case.


**Example**

```json
{
  "my_value_key": "my_value"
}
```


- `customer_identifier` *string*: Use this as a tag to identify the user associated with the API call. See the [details of customer identifier here.](/documentation/features/user-analytics/customer-identifier)
  
**Example**

```json
{
    //...other_params,
    "customer_identifier": "user_123"
}
```


- `customer_email` *string*: This is the email address of the user associated with the API call. You can add your corresponding user's email address to the request.
  
  You could also edit customer's emails on the platform. Check the [details of user editing here.](/api-reference/observe/users/update-user)
    
**Example**

```json
{
    //...other_params,
    "customer_email": "hendrix@respan.ai"
}
```


- `thread_identifier` *string*: See spans as a conversation thread. Pass all spans with the same `thread_identifier` to see them in the same thread.
    
**Example**

```json
{
    //...other_params,
    "thread_identifier": "test_thread"
}
```


- `request_breakdown` *boolean*: Adding this returns the summarization of the response in the response body. If streaming is on, the metrics will be streamed as the last chunk.

  
**Properties**


```json Regular Response
{
  "id": "chatcmpl-7476cf3f-fcc9-4902-a548-a12489856d8a",
  //... main part of the response body ...
  "request_breakdown": {
    "prompt_tokens": 6,
    "completion_tokens": 9,
    "cost": 4.8e-5,
    "prompt_messages": [
      {
        "role": "user",
        "content": "How are you doing today?"
      }
    ],
    "completion_message": {
      "content": " I'm doing well, thanks for asking!",
      "role": "assistant"
    },
    "model": "claude-2",
    "cached": false,
    "timestamp": "2024-02-20T01:23:39.329729Z",
    "status_code": 200,
    "stream": false,
    "latency": 1.8415491580963135,
    "scores": {},
    "category": "Questions",
    "metadata": {},
    "routing_time": 0.18612787732854486,
    "full_request": {
      "messages": [
        {
          "role": "user",
          "content": "How are you doing today?"
        }
      ],
      "model": "claude-2",
      "logprobs": true
    },
    "sentiment_score": 0
  }
}
```
```json Streaming Response
//... other chunks ...
// The following is the last chunk
{
  "id": "request_breakdown",
  "choices": [
    {
      "delta": { "content": null, "role": "assistant" },
      "finish_reason": "stop",
      "request_breakdown": {
        "prompt_tokens": 6,
        "completion_tokens": 9,
        "cost": 4.8e-5, //  In usd
        "prompt_messages": [
          {
            "role": "user",
            "content": "How are you doing today?"
          }
        ],
        "completion_message": {
          "content": " I'm doing well, thanks for asking!",
          "role": "assistant"
        },
        "model": "claude-2",
        "cached": false,
        "timestamp": "2024-02-20T01:23:39.329729Z",
        "status_code": 200,
        "stream": false,
        "latency": 1.8415491580963135, // in seconds
        "scores": {},
        "category": "Questions",
        "metadata": {},
        "routing_time": 0.18612787732854486, // in seconds
        "full_request": {
          "messages": [
            {
              "role": "user",
              "content": "How are you doing today?"
            }
          ],
          "model": "claude-2",
          "logprobs": true
        },
        "sentiment_score": 0
      },
      "index": 0,
      "message": { "content": null, "role": "assistant" }
    }
  ],
  "created": 1706100589,
  "model": "extra_parameter",
  "object": "chat.completion.chunk",
  "system_fingerprint": null,
  "usage": {}
}
```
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
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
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

<details><summary><code>client.multimodal.<a href="/src/api/resources/multimodal/client/Client.ts">assemblyaiIntegration</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Use Respan gateway to call and log AssemblyAI speech-to-text models.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
X-Assemblyai-Api-Key: YOUR_ASSEMBLYAI_API_KEY
```

## Path Parameters


- `transcript_id` *string* **required**: The AssemblyAI transcript ID to retrieve.


## Headers


- `X-Assemblyai-Api-Key` *string* **required**: Your AssemblyAI API key for authentication with AssemblyAI services.


## Examples


```python Python


url = "https://api.respan.ai/api/assemblyai/v2/transcript/{transcript_id}"
headers = {
    "Authorization": "Bearer YOUR_RESPAN_API_KEY",
    "X-Assemblyai-Api-Key": "YOUR_ASSEMBLYAI_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/assemblyai/v2/transcript/{transcript_id}" \
  -H "Authorization: Bearer YOUR_RESPAN_API_KEY" \
  -H "X-Assemblyai-Api-Key: YOUR_ASSEMBLYAI_API_KEY"
```


<Note>
For more details on using AssemblyAI with Respan, see the [AssemblyAI integration guide](/integrations/dev-tools/assembly-ai).
</Note>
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
<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">retrievePrompts</a>() -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint allows you to get a list of prompts that you have created.

## Get prompt list

Send a GET request to the `/prompts/` endpoint to get a list of prompts that you have created.


```python example.py


url = "https://api.respan.ai/api/prompts/"
api_key = "YOUR_RESPAN_API_KEY" # Replace with your actual Respan API key
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```typescript example.ts
fetch('https://api.respan.ai/api/prompts/', 
{
  method: 'GET',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
    }
})
.then(response => response.json())
.then(data => console.log(data));
```


## Get a single prompt

You can get a single prompt by sending a GET request to the `/prompts/{prompt_id}/` endpoint.


```python example.py


url = "https://api.respan.ai/api/prompts/{prompt_id}/"
api_key = "YOUR_RESPAN_API_KEY" # Replace with your actual Respan API key
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```typescript example.ts
fetch('https://api.respan.ai/api/prompts/{prompt_id}/', 
{
  method: 'GET',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
    }
})
.then(response => response.json())
.then(data => console.log(data));
```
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
await client.prompts.retrievePrompts();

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

You can create a prompt by sending a POST request to the prompts endpoint. The request should include the name of the prompt and an optional description.

After you created a prompt, you can create versions of the prompt by sending a POST request to the[ prompt versions endpoint](/api-reference/develop/prompts/prompt-versions/create-prompt-version).


- `name` *string* **required**: The name of the prompt.


- `description` *string*: Description of the prompt


```Python Python


url = "https://api.respan.ai/api/prompts/"
api_key = "YOUR_RESPAN_API_KEY" # Replace with your actual Respan API key
data = {
    "name": "Your Prompt Name",
    "description": "Your Prompt Description"
}
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```TypeScript TypeScript
// Define the function with TypeScript

fetch('https://api.respan.ai/api/prompts/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
    },
    body: JSON.stringify({
        name: "Your Prompt Name",
        description: "Your Prompt Description"
    })
})
.then(response => response.json())
.then(data => console.log(data));
```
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
    name: "name"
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

Retrieves a specific prompt by ID, including its current version, live version, and tags.


```Python Python
import requests

url = "https://api.respan.ai/api/prompts/{prompt_id}/"
api_key = "YOUR_RESPAN_API_KEY"
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```TypeScript TypeScript
fetch('https://api.respan.ai/api/prompts/{prompt_id}/', {
  method: 'GET',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
  }
})
.then(response => response.json())
.then(data => console.log(data));
```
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

You can delete a prompt by sending a DELETE request to the prompt endpoint.

## Example


```python example.py


url = "https://api.respan.ai/api/prompts/{prompt_id}/"
api_key = "YOUR_RESPAN_API_KEY" # Replace with your actual Respan API key
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.delete(url, headers=headers)
print(response.json())
```

```typescript example.ts
fetch('https://api.respan.ai/api/prompts/{prompt_id}/', 
{
  method: 'DELETE',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
    }
})
.then(response => response.json())
.then(data => console.log(data));
```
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

You can update a prompt by sending a PATCH request to the prompt endpoint. The request should include the name of the prompt and an optional description.


- `name` *string*: The name of the prompt.


- `description` *string*: Description of the prompt


```Python Python


url = "https://api.respan.ai/api/prompts/{prompt_id}/"
api_key = "YOUR_RESPAN_API_KEY" # Replace with your actual Respan API key
data = {
    "name": "Your Prompt Name",
    "description": "Your Prompt Description"
}
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```TypeScript TypeScript
// Define the function with TypeScript

fetch('https://api.respan.ai/api/prompts/{prompt_id}/', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
    },
    body: JSON.stringify({
        name: "Your Prompt Name",
        description: "Your Prompt Description"
    })
})
.then(response => response.json())
.then(data => console.log(data));
```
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
    prompt_id: "prompt_id",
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

This endpoint allows you to get a list of versions of a prompt.

## Get prompt versions


```python example.py


url = "https://api.respan.ai/api/prompts/{prompt_id}/versions/"
api_key = "YOUR_RESPAN_API_KEY" # Replace with your actual Respan API key
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```typescript example.ts
fetch('https://api.respan.ai/api/prompts/{prompt_id}/versions/', 
{
  method: 'GET',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
    }
})
.then(response => response.json())
.then(data => console.log(data));
```


## Get a single prompt version

You can get a single prompt version by sending a GET request to the `api/prompts/{prompt_id}/versions/{version}/` endpoint.


```python example.py


url = "https://api.respan.ai/api/prompts/{prompt_id}/versions/{version}/"
api_key = "YOUR_RESPAN_API_KEY" # Replace with your actual Respan API key
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```typescript example.ts
fetch('https://api.respan.ai/api/prompts/{prompt_id}/versions/{version}/', 
{
  method: 'GET',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
    }
})
.then(response => response.json())
.then(data => console.log(data));
```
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

You can create a prompt version by sending a POST request to the prompt versions endpoint. The request should include the list of messages for the prompt version, the model you want to use, and other optional parameters. After you created a prompt version, you can deploy it as the live version by setting the `deploy` parameter to `true`. 

Get the `prompt_id` from the [prompts endpoint](/api-reference/develop/prompts/create-prompt).


- `messages` *array* **required**: The list of messages for the prompt version. If you want to add a variable, you can use the following format: `{{variable_name}}`.
    
**Example**

```json
{
"messages": [
    {"role": "system", "content": "You are a helpful {{role}}."}, // role could be assistant, teacher, etc.
    {"role": "user", "content": "Hello, how are you?"}
  ],
}
```


- `model` *string* **required**: Speciy the model you want to use in this version.


- `description` *string*: Description of the prompt version


- `stream` *boolean*: Whether the prompt version should be streamed or not. Default is `false`.


- `temperature` *float*: The temperature of the model.


- `max_tokens` *integer*: The maximum number of tokens to generate.


- `top_p` *float*: The nucleus sampling probability.


- `frequency_penalty` *float*: Specify how much to penalize new tokens based on their existing frequency in the text so far. Decreases the model's likelihood of repeating the same line verbatim


- `presence_penalty` *float*: Specify how much to penalize new tokens based on whether they appear in the text so far. Increases the model's likelihood of talking about new topics


- `variables` *object*: The list of variables for the prompt version. You can use these variables in the messages.
    
**Example**

```json
{
  "variables": {
    "role": ["assistant", "teacher", "student"]
  }
}
```


- `fallback_models` *array*: The list of fallback models for the prompt version. Check out [fallback models](/documentation/features/gateway/advanced-configuration#fallback-models) for more information.
    
**Example**

```json
{
  "fallback_models": ["gpt-4o", "gpt-4o-mini"]
}
```


- `tools` *array*: The list of tools to use for the prompt version. Check out [function calling](/documentation/features/gateway/advanced-configuration#function-calling) for more information.
    
**Example**

```json
{
"tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "parameters": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state, e.g. San Francisco, CA"
            }
          },
          "required": ["location"]
        }
      }
    }
  ],
}
```


```Python Python


url = "https://api.respan.ai/api/prompts/{prompt_id}/versions/"
api_key = "YOUR_RESPAN_API_KEY" # Replace with your actual Respan API key
data = {
"description": "A description of the prompt version",
  "messages": [
    {"role": "system", "content": "You are a helpful {{role}}."},
    {"role": "user", "content": "Hello, how are you?"}
  ],
  "model": "gpt-3.5-turbo",
  "stream": False,
  "temperature": 0.7,
  "max_tokens": 256,
  "top_p": 1.0,
  "frequency_penalty": 0.0,
  "presence_penalty": 0.0,
  "variables": {},
  "fallback_models": ["gpt-3.5-turbo-16k", "gpt-4"],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "parameters": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state, e.g. San Francisco, CA"
            }
          },
          "required": ["location"]
        }
      }
    }
  ],
  "deploy": True
}
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```TypeScript TypeScript
// Define the function with TypeScript

fetch('https://api.respan.ai/api/prompts/{prompt_id}/versions/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
    },
    body: JSON.stringify({
        description: "A description of the prompt version",
        messages: [
            {"role": "system", "content": "You are a helpful {{role}}."},
            {"role": "user", "content": "Hello, how are you?"}
        ],
        model: "gpt-3.5-turbo",
        stream: false,
        temperature: 0.7,
        max_tokens: 256,
        top_p: 1.0,
        frequency_penalty: 0.0,
        presence_penalty: 0.0,
        variables: {},
        fallback_models: ["gpt-3.5-turbo-16k", "gpt-4"],
        tools: [
            {
                "type": "function",
                "function": {
                    "name": "get_weather",
                    "description": "Get the current weather in a given location",
                    "parameters": {
                        "type": "object",
                        "properties": {
                            "location": {
                                "type": "string",
                                "description": "The city and state, e.g. San Francisco, CA"
                            }
                        },
                        "required": ["location"]
                    }
                }
            }
        ],
        deploy: true
    })
})
.then(response => response.json())
.then(data => console.log(data));
```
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
    prompt_id: "prompt_id",
    messages: ["messages"],
    model: "model"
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

Retrieves a specific version of a prompt by version number.


```Python Python
import requests

url = "https://api.respan.ai/api/prompts/{prompt_id}/versions/{version}/"
api_key = "YOUR_RESPAN_API_KEY"
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```TypeScript TypeScript
fetch('https://api.respan.ai/api/prompts/{prompt_id}/versions/{version}/', {
  method: 'GET',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
  }
})
.then(response => response.json())
.then(data => console.log(data));
```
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

You can delete a prompt version by sending a DELETE request to the prompt version endpoint.

## Example


```python example.py


url = "https://api.respan.ai/api/prompts/{prompt_id}/versions/{version}/"
api_key = "YOUR_RESPAN_API_KEY" # Replace with your actual Respan API key
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.delete(url, headers=headers)
print(response.json())
```

```typescript example.ts
fetch('https://api.respan.ai/api/prompts/{prompt_id}/versions/{version}/', 
{
  method: 'DELETE',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
    }
})
.then(response => response.json())
.then(data => console.log(data));
```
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

You can update a prompt version by sending a PATCH request to the prompt version endpoint. The request should include the name of the prompt version, and the list of fallback models, tools, and whether to deploy this version as the live version.


- `messages` *array* **required**: The list of messages for the prompt version. If you want to add a variable, you can use the following format: `{{variable_name}}`.
    
**Example**

```json
{
"messages": [
    {"role": "system", "content": "You are a helpful {{role}}."}, // role could be assistant, teacher, etc.
    {"role": "user", "content": "Hello, how are you?"}
  ],
}
```


- `model` *string* **required**: Speciy the model you want to use in this version.


- `description` *string*: Description of the prompt version


- `stream` *boolean*: Whether the prompt version should be streamed or not. Default is `false`.


- `temperature` *float*: The temperature of the model.


- `max_tokens` *integer*: The maximum number of tokens to generate.


- `top_p` *float*: The nucleus sampling probability.


- `frequency_penalty` *float*: Specify how much to penalize new tokens based on their existing frequency in the text so far. Decreases the model's likelihood of repeating the same line verbatim


- `presence_penalty` *float*: Specify how much to penalize new tokens based on whether they appear in the text so far. Increases the model’s likelihood of talking about new topics


- `variables` *object*: The list of variables for the prompt version. You can use these variables in the messages.
    
**Example**

```json
{
  "variables": {
    "role": ["assistant", "teacher", "student"]
  }
}
```


- `fallback_models` *array*: The list of fallback models for the prompt version. Check out [fallback models](/documentation/features/gateway/advanced-configuration#fallback-models) for more information.
    
**Example**

```json
{
  "fallback_models": ["gpt-4o", "gpt-4o-mini"]
}
```



- `tools` *array*: The list of tools to use for the prompt version. Check out [tools](/documentation/features/gateway/advanced-configuration#function-calling) for more information.
    
**Example**

```json
{
"tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "parameters": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state, e.g. San Francisco, CA"
            }
          },
          "required": ["location"]
        }
      }
    }
  ],
}
```


- `deploy` *boolean*: Whether to deploy this version as the live version. Default is `false`. A newer version must exist to deploy a previous version. For example, to deploy v2, v3 must already exist.


```Python Python


url = "https://api.respan.ai/api/prompts/{prompt_id}/versions/{version}/"
api_key = "YOUR_RESPAN_API_KEY" # Replace with your actual Respan API key
data = {
"description": "A description of the prompt version",
  "messages": [
    {"role": "system", "content": "You are a helpful {{role}}."},
    {"role": "user", "content": "Hello, how are you?"}
  ],
  "model": "gpt-3.5-turbo",
  "stream": false,
  "temperature": 0.7,
  "max_tokens": 256,
  "top_p": 1.0,
  "frequency_penalty": 0.0,
  "presence_penalty": 0.0,
  "variables": {},
  "fallback_models": ["gpt-3.5-turbo-16k", "gpt-4"],
}
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```TypeScript TypeScript
// Define the function with TypeScript

fetch('https://api.respan.ai/api/prompts/{prompt_id}/versions/{version}/', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
    },
    body: JSON.stringify({
        description: "A description of the prompt version",
        messages: [
            {role: "system", content: "You are a helpful {{role}}."},
            {role: "user", content: "Hello, how are you?"}
        ],
        model: "gpt-3.5-turbo",
        stream: false,
        temperature: 0.7,
        max_tokens: 256,
        top_p: 1.0,
        frequency_penalty: 0.0,
        presence_penalty: 0.0,
        variables: {},
        fallback_models: ["gpt-3.5-turbo-16k", "gpt-4"],
    })
})
.then(response => response.json())
.then(data => console.log(data));
```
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
    prompt_id: "prompt_id",
    version: "version",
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

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">listPrompts</a>({ ...params }) -> Respan.ListPromptsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists prompts with advanced filtering and pagination.

**Query Parameters:**
- `page` (integer, optional): Page number (default: 1)
- `page_size` (integer, optional): Number of items per page (default: 25, max: 100)
- `sort_by` (string, optional): Sort field (e.g., `-current_version__updated_at`, `-id`)


```Python Python
import requests

url = "https://api.respan.ai/api/prompts/list/"
api_key = "YOUR_RESPAN_API_KEY"
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}
params = {
    "page": 1,
    "page_size": 25
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

```TypeScript TypeScript
fetch('https://api.respan.ai/api/prompts/list/?page=1&page_size=25', {
  method: 'GET',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
  }
})
.then(response => response.json())
.then(data => console.log(data));
```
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
await client.prompts.listPrompts();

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

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">getPromptsSummary</a>() -> Respan.GetPromptsSummaryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns summary statistics for all prompts.


```Python Python
import requests

url = "https://api.respan.ai/api/prompts/summary/"
api_key = "YOUR_RESPAN_API_KEY"
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```TypeScript TypeScript
fetch('https://api.respan.ai/api/prompts/summary/', {
  method: 'GET',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
  }
})
.then(response => response.json())
.then(data => console.log(data));
```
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
await client.prompts.getPromptsSummary();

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

Returns summary statistics for prompts matching the given filters. When no filters are provided, returns the total count across all prompts.


```Python Python
import requests

url = "https://api.respan.ai/api/prompts/summary/"
api_key = "YOUR_RESPAN_API_KEY"
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}
data = {
    "filters": {
        "name": {
            "operator": "icontains",
            "value": "support"
        }
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```TypeScript TypeScript
fetch('https://api.respan.ai/api/prompts/summary/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
  },
  body: JSON.stringify({
    filters: {
      name: {
        operator: 'icontains',
        value: 'support'
      }
    }
  })
})
.then(response => response.json())
.then(data => console.log(data));
```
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
await client.prompts.getPromptsSummaryWithFilters();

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

<details><summary><code>client.prompts.<a href="/src/api/resources/prompts/client/Client.ts">commitDraftVersion</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Atomically commits the current draft version. This creates a new readonly snapshot of the draft content and bumps the draft version number by 1.


- `description` *string*: Commit message describing the changes.


```Python Python
import requests

url = "https://api.respan.ai/api/prompts/{prompt_id}/commits/"
api_key = "YOUR_RESPAN_API_KEY"
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}
data = {
    "description": "Improved system prompt for better context handling"
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```TypeScript TypeScript
fetch('https://api.respan.ai/api/prompts/{prompt_id}/commits/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
  },
  body: JSON.stringify({
    description: 'Improved system prompt for better context handling'
  })
})
.then(response => response.json())
.then(data => console.log(data));
```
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

Sets a committed version as the live (deployed) version. The version must be committed (readonly) first. Deploying a new version automatically un-deploys the previous live version.


- `version` *integer* **required**: The version number to deploy.


```Python Python
import requests

url = "https://api.respan.ai/api/prompts/{prompt_id}/deployments/"
api_key = "YOUR_RESPAN_API_KEY"
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}
data = {
    "version": 3
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```TypeScript TypeScript
fetch('https://api.respan.ai/api/prompts/{prompt_id}/deployments/', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_RESPAN_API_KEY'
  },
  body: JSON.stringify({
    version: 3
  })
})
.then(response => response.json())
.then(data => console.log(data));
```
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
    prompt_id: "prompt_id",
    version: 1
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

## Testsets
<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">createTestset</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new testset for evaluation.

## Authentication

- API key: `Authorization: Bearer `

## Request Body


```json Request
{
  "name": "Test API Key Dataset",
  "description": "Dataset for testing new features",
  "column_definitions": [
    {
      "field": "input"
    },
    {
      "field": "expected_output"
    }
  ],
  "starred": false
}
```


## Examples


```python Python


url = "https://api.respan.ai/api/testsets"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "name": "Test API Key Dataset",
    "description": "Dataset for testing new features",
    "column_definitions": [
        {"field": "input"},
        {"field": "expected_output"}
    ],
    "starred": False
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/testsets" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test API Key Dataset",
    "column_definitions": [
      {"field": "input"},
      {"field": "expected_output"}
    ]
  }'
```


## Response


```json 200 OK
{
  "id": "testset_id_123",
  "name": "Test API Key Dataset",
  "description": "Dataset for testing new features",
  "column_definitions": [
    {"field": "input"},
    {"field": "expected_output"}
  ]
}
```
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
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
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

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">listTestsets</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all testsets with optional filtering.

## Authentication

- API key: `Authorization: Bearer `

## Request Body


```json Request
{
  "filters": {
    "name": {
      "value": "E"
    }
  }
}
```


## Examples


```python Python


url = "https://api.respan.ai/api/testsets/list"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "filters": {
        "name": {
            "value": "E"
        }
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/testsets/list" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "name": {
        "value": "E"
      }
    }
  }'
```


## Response


```json 200 OK
{
  "count": 1,
  "results": [
    {
      "id": "testset_id_123",
      "name": "Example Testset",
      "description": "Example description"
    }
  ]
}
```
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
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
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

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">retrieveTestset</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific testset by ID.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `testset_id` *string* **required**: The ID of the testset to retrieve.


## Examples


```python Python


testset_id = "testset_id_123"
url = f"https://api.respan.ai/api/testsets/{testset_id}"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/testsets/{testset_id}" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json 200 OK
{
  "id": "testset_id_123",
  "name": "Test API Key Dataset",
  "description": "Dataset for testing new features",
  "column_definitions": [
    {"field": "input"},
    {"field": "expected_output"}
  ]
}
```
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

Delete a testset.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `testset_id` *string* **required**: The ID of the testset to delete.


## Examples


```python Python


testset_id = "testset_id_123"
url = f"https://api.respan.ai/api/testsets/{testset_id}"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.delete(url, headers=headers)
print(response.status_code)
```

```bash cURL
curl -X DELETE "https://api.respan.ai/api/testsets/{testset_id}" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json 204 No Content
```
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

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">updateTestset</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a testset's metadata.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `testset_id` *string* **required**: The ID of the testset to update.


## Request Body


```json Request
{
  "name": "Updated Test API Dataset",
  "starred": false,
  "description": "Updated description for the dataset"
}
```


## Examples


```python Python


testset_id = "testset_id_123"
url = f"https://api.respan.ai/api/testsets/{testset_id}"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "name": "Updated Test API Dataset",
    "description": "Updated description for the dataset"
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/testsets/{testset_id}" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Updated Test API Dataset",
    "description": "Updated description"
  }'
```


## Response


```json 200 OK
{
  "id": "testset_id_123",
  "name": "Updated Test API Dataset",
  "description": "Updated description for the dataset"
}
```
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
    testset_id: "testset_id",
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

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">listTestsetRows</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all rows in a testset.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `testset_id` *string* **required**: The ID of the testset to list rows from.


## Examples


```python Python


testset_id = "testset_id_123"
url = f"https://api.respan.ai/api/testsets/{testset_id}/rows"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/testsets/{testset_id}/rows" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json 200 OK
{
  "count": 2,
  "results": [
    {
      "row_index": 0,
      "row_data": {
        "input": "sdf"
      }
    },
    {
      "row_index": 1,
      "row_data": {
        "expected_output": "ccc"
      }
    }
  ]
}
```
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

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">createTestsetRows</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Add rows to a testset.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `testset_id` *string* **required**: The ID of the testset to add rows to.


## Request Body


```json Request
[
  {
    "row_data": {
      "input": "sdf"
    }
  },
  {
    "row_data": {
      "expected_output": "ccc"
    }
  }
]
```


## Examples


```python Python


testset_id = "testset_id_123"
url = f"https://api.respan.ai/api/testsets/{testset_id}/rows"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = [
    {
        "row_data": {
            "input": "sdf"
        }
    },
    {
        "row_data": {
            "expected_output": "ccc"
        }
    }
]

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/testsets/{testset_id}/rows" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "row_data": {
        "input": "sdf"
      }
    }
  ]'
```


## Response


```json 200 OK
{
  "created": 2,
  "rows": [
    {
      "row_index": 0,
      "row_data": {
        "input": "sdf"
      }
    }
  ]
}
```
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
    testset_id: "testset_id",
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

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `testset_id` *string* **required**: The ID of the testset.


- `row_index` *integer* **required**: The index of the row to delete.


## Examples


```python Python


testset_id = "testset_id_123"
row_index = 0
url = f"https://api.respan.ai/api/testsets/{testset_id}/rows/{row_index}"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.delete(url, headers=headers)
print(response.status_code)
```

```bash cURL
curl -X DELETE "https://api.respan.ai/api/testsets/{testset_id}/rows/{row_index}" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json 204 No Content
```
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

<details><summary><code>client.testsets.<a href="/src/api/resources/testsets/client/Client.ts">updateTestsetRow</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a specific row in a testset.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `testset_id` *string* **required**: The ID of the testset.


- `row_index` *integer* **required**: The index of the row to update.


## Request Body


```json Request
{
  "row_data": {
    "name": "Alice",
    "variable1": "",
    "first_name": "raymond",
    "object_var": { "some_key": "some_var" },
    "variable_1": "the_row_with_object"
  }
}
```


## Examples


```python Python


testset_id = "testset_id_123"
row_index = 0
url = f"https://api.respan.ai/api/testsets/{testset_id}/rows/{row_index}"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "row_data": {
        "name": "Alice",
        "first_name": "raymond"
    }
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/testsets/{testset_id}/rows/{row_index}" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "row_data": {
      "name": "Alice"
    }
  }'
```


## Response


```json 200 OK
{
  "row_index": 0,
  "row_data": {
    "name": "Alice",
    "first_name": "raymond"
  }
}
```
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
    testset_id: "testset_id",
    row_index: 1,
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

Creates a new experiment with workflows. Supports three workflow types:
- **Custom**: Submit your own workflow results via API
- **Completion**: Direct LLM completions with custom parameters
- **Prompt**: Load and render Jinja2 prompt templates with dataset variables

For custom workflows, the system creates placeholder traces that you update with your results. For built-in workflows (prompt/completion), execution starts automatically in the background.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

## Parameters


- `name` *string* **required**: The name of the experiment.


- `description` *string*: Description of the experiment.


- `dataset_id` *string* **required**: The ID of the dataset to run the experiment on.


- `workflows` *array* **required**: List of workflow configurations.
  
**Properties**


- `type` *string* **required**: Type of workflow. Options: `custom`, `completion`, or `prompt`.
      - `custom`: Submit your own workflow results
      - `completion`: Direct LLM completions
      - `prompt`: Load and render Jinja2 prompt templates

    
- `config` *object*: Configuration for the workflow. Structure depends on workflow type:
      
**Custom Workflow Config**


- `allow_submission` *boolean*: Allow trace updates (default: true).

        
- `timeout_hours` *number*: Submission timeout in hours.


      
**Completion Workflow Config**


- `model` *string* **required**: Model identifier (e.g., "gpt-4o-mini").

        
- `temperature` *number*: Sampling temperature (0-2, default: 1.0).

        
- `max_tokens` *integer*: Maximum completion tokens (default: 150).

        
- `top_p` *number*: Nucleus sampling (0-1, default: 1.0).

        
- `frequency_penalty` *number*: Frequency penalty (-2 to 2, default: 0).

        
- `presence_penalty` *number*: Presence penalty (-2 to 2, default: 0).

        
- `stop` *string or array*: Stop sequences.

        
- `response_format` *object*: Response format (e.g., `{"type": "json_object"}`).

        
- `tools` *array*: Function calling tools.

        
- `tool_choice` *string or object*: Tool choice strategy.

        
- `reasoning_effort` *string*: Reasoning effort for o1 models.


      
**Prompt Workflow Config**


- `prompt_id` *string* **required**: Prompt identifier to load and render.


- `evaluator_slugs` *array*: List of evaluator slugs to run on the experiment results.


## Response

```json
{
  "id": "experiment-123",
  "name": "My Custom Workflow Experiment",
  "description": "Testing custom workflow implementation",
  "dataset_id": "your-dataset-id",
  "workflows": [
    {
      "type": "custom",
      "config": {
        "allow_submission": true,
        "timeout_hours": 24
      }
    }
  ],
  "evaluator_slugs": [
    "response_quality_v1",
    "factual_accuracy"
  ],
  "status": "running",
  "created_at": "2025-11-18T10:00:00Z",
  "updated_at": "2025-11-18T10:00:00Z"
}
```

## Examples

### Custom Workflow

```bash
curl -X POST "https://api.respan.ai/api/v2/experiments/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Custom Processing Experiment",
    "dataset_id": "dataset-123",
    "workflows": [{"type": "custom", "config": {"allow_submission": true}}],
    "evaluator_slugs": ["response_quality_v1"]
  }'
```

### Completion Workflow

```bash
curl -X POST "https://api.respan.ai/api/v2/experiments/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Completion Experiment",
    "dataset_id": "dataset-123",
    "workflows": [{
      "type": "completion",
      "config": {
        "model": "gpt-4o-mini",
        "temperature": 0.7,
        "max_tokens": 150
      }
    }],
    "evaluator_slugs": ["response_quality_v1"]
  }'
```

### Prompt Workflow

```bash
curl -X POST "https://api.respan.ai/api/v2/experiments/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Prompt Experiment",
    "dataset_id": "dataset-123",
    "workflows": [{
      "type": "prompt",
      "config": {
        "prompt_id": "6caa11b48d4d440986b3eb3b96ae795e"
      }
    }],
    "evaluator_slugs": ["response_quality_v1"]
  }'
```

## Workflow Rules

**✅ Valid Combinations:**
- Single custom workflow
- Single built-in workflow (prompt or completion)
- Multiple built-in workflows chained together

**❌ Invalid Combinations:**
- Multiple custom workflows
- Custom workflow + built-in workflow
- Mixing custom and built-in types

**Chaining (Built-in Only):**
When you configure multiple built-in workflows, they execute in sequence - the output of one becomes the input of the next.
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
    name: "name",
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

<details><summary><code>client.experiments.<a href="/src/api/resources/experiments/client/Client.ts">listExperiments</a>() -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all experiments using the V2 API.

## Authentication

- API key: `Authorization: Bearer `

## Examples


```python Python


url = "https://api.respan.ai/api/v2/experiments/list"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/v2/experiments/list" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json 200 OK
{
  "count": 1,
  "results": [
    {
      "id": "experiment_id_123",
      "name": "My Experiment V2",
      "dataset_id": "dataset_id_123"
    }
  ]
}
```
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
await client.experiments.listExperiments();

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

Search experiments using filters with the V2 API.

## Authentication

- API key: `Authorization: Bearer `

## Request Body


```json Request
{
  "filters": {
    "name": {
      "operator": "startswith",
      "value": "K"
    }
  }
}
```


## Examples


```python Python


url = "https://api.respan.ai/api/v2/experiments/list"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "filters": {
        "name": {
            "operator": "startswith",
            "value": "K"
        }
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/v2/experiments/list" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "name": {
        "operator": "startswith",
        "value": "K"
      }
    }
  }'
```


## Response


```json 200 OK
{
  "count": 1,
  "results": [
    {
      "id": "experiment_id_123",
      "name": "K Experiment",
      "dataset_id": "dataset_id_123"
    }
  ]
}
```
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
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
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

Retrieve a specific experiment by ID using the V2 API.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `experiment_id` *string* **required**: The ID of the experiment to retrieve.


## Examples


```python Python


experiment_id = "experiment_id_123"
url = f"https://api.respan.ai/api/v2/experiments/{experiment_id}"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/v2/experiments/{experiment_id}" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json 200 OK
{
  "id": "experiment_id_123",
  "name": "My Experiment V2",
  "dataset_id": "dataset_id_123",
  "workflows": [],
  "evaluator_slugs": []
}
```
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

Delete an experiment using the V2 API.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `experiment_id` *string* **required**: The ID of the experiment to delete.


## Examples


```python Python


experiment_id = "experiment_id_123"
url = f"https://api.respan.ai/api/v2/experiments/{experiment_id}"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.delete(url, headers=headers)
print(response.status_code)
```

```bash cURL
curl -X DELETE "https://api.respan.ai/api/v2/experiments/{experiment_id}" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json 204 No Content
```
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

<details><summary><code>client.experiments.<a href="/src/api/resources/experiments/client/Client.ts">listExperimentSpans</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all spans for an experiment using the V2 API.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `experiment_id` *string* **required**: The ID of the experiment to list spans for.


## Examples


```python Python


experiment_id = "experiment_id_123"
url = f"https://api.respan.ai/api/v2/experiments/{experiment_id}/logs/list/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/v2/experiments/{experiment_id}/logs/list/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json 200 OK
{
  "count": 1,
  "results": [
    {
      "id": "log_id_123",
      "input": {},
      "output": {}
    }
  ]
}
```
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
await client.experiments.listExperimentSpans({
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

**request:** `Respan.ListExperimentSpansRequest` 
    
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

Search experiment spans using filters with the V2 API.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `experiment_id` *string* **required**: The ID of the experiment to search spans for.


## Request Body


```json Request
{
  "filters": {
    "comparison_key": {
      "operator": "in",
      "value": ["b7c84ae535cf66aef2f862eb260a14bd1aa9310220076cf196fec40860ac0d11"]
    }
  }
}
```


## Examples


```python Python


experiment_id = "experiment_id_123"
url = f"https://api.respan.ai/api/v2/experiments/{experiment_id}/logs/list"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "filters": {
        "comparison_key": {
            "operator": "in",
            "value": ["b7c84ae535cf66aef2f862eb260a14bd1aa9310220076cf196fec40860ac0d11"]
        }
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/v2/experiments/{experiment_id}/logs/list" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "comparison_key": {
        "operator": "in",
        "value": ["key_123"]
      }
    }
  }'
```


## Response


```json 200 OK
{
  "count": 1,
  "results": [
    {
      "id": "log_id_123",
      "input": {},
      "output": {},
      "comparison_key": "b7c84ae535cf66aef2f862eb260a14bd1aa9310220076cf196fec40860ac0d11"
    }
  ]
}
```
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
    experiment_id: "experiment_id",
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

Retrieve a specific log from an experiment using the V2 API.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `experiment_id` *string* **required**: The ID of the experiment.


- `log_id` *string* **required**: The ID of the log to retrieve.


## Examples


```python Python


experiment_id = "experiment_id_123"
log_id = "log_id_123"
url = f"https://api.respan.ai/api/v2/experiments/{experiment_id}/logs/{log_id}"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/v2/experiments/{experiment_id}/logs/{log_id}" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json 200 OK
{
  "id": "log_id_123",
  "input": {
    "current_prompt_version": "v1"
  },
  "output": {
    "result": "output_value"
  },
  "comparison_key": "b7c84ae535cf66aef2f862eb260a14bd1aa9310220076cf196fec40860ac0d11"
}
```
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

Update a specific log in an experiment using the V2 API.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `experiment_id` *string* **required**: The ID of the experiment.


- `log_id` *string* **required**: The ID of the log to update.


## Request Body


```json Request
{
  "output": {
    "output": "This is the output of the custom workflow"
  }
}
```


## Examples


```python Python


experiment_id = "experiment_id_123"
log_id = "log_id_123"
url = f"https://api.respan.ai/api/v2/experiments/{experiment_id}/logs/{log_id}"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "output": {
        "output": "This is the output of the custom workflow"
    }
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/v2/experiments/{experiment_id}/logs/{log_id}" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "output": {
      "output": "This is the output of the custom workflow"
    }
  }'
```


## Response


```json 200 OK
{
  "id": "log_id_123",
  "input": {},
  "output": {
    "output": "This is the output of the custom workflow"
  }
}
```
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

Retrieves aggregated summary statistics for experiment traces matching the current filters. This is useful for getting overview metrics without retrieving individual traces.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `experiment_id` *string* **required**: The ID of the experiment to get summary statistics for.


## Query Parameters


- `start_time` *string* **required**: Filter start time (ISO format).


- `end_time` *string* **required**: Filter end time (ISO format).


## POST Request Body (Optional)

For advanced filtering, you can send a POST request with filters in the body:


```json Request
{
  "filters": [
    {
      "field": "status",
      "operator": "=",
      "value": "completed"
    },
    {
      "field": "total_cost",
      "operator": ">=",
      "value": 0.01
    }
  ]
}
```


**Supported Filter Operators:**
- `=` or `""`: Exact match
- `!=` or `"not"`: Not equal
- `>`, `>=`, `<`, `<=` or `"gt"`, `"gte"`, `"lt"`, `"lte"`: Numeric comparisons
- `contains`: String contains (case-insensitive)
- `startsWith`: String starts with
- `endsWith`: String ends with
- `in` or `IN`: Value in list
- `not_in` or `NOT IN`: Value not in list

<Note>
For more filter operators and examples, see the [Filters API Reference](/api-reference/reference/filters-api-reference).
</Note>

## Examples


```python Python


experiment_id = "experiment_id_123"
url = f"https://api.respan.ai/api/v2/experiments/{experiment_id}/logs/summary/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

# GET request
response = requests.get(url, headers=headers)
print(response.json())

# POST request with filtering
data = {
    "filters": [
        {
            "field": "status",
            "operator": "=",
            "value": "completed"
        }
    ]
}
response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
# GET request
curl -X GET "https://api.respan.ai/api/v2/experiments/{experiment_id}/logs/summary/" \
  -H "Authorization: Bearer YOUR_API_KEY"

# POST request with filtering
curl -X POST "https://api.respan.ai/api/v2/experiments/{experiment_id}/logs/summary/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": [
      {
        "field": "status",
        "operator": "=",
        "value": "completed"
      }
    ]
  }'
```


## Response


```json 200 OK
{
  "total_count": 150,
  "total_cost": 12.45,
  "total_tokens": 50000,
  "total_prompt_tokens": 30000,
  "total_completion_tokens": 20000,
  "avg_latency": 1.23
}
```


**Response Fields:**
- `total_count`: Total number of traces matching filters
- `total_cost`: Sum of all trace costs (in dollars)
- `total_tokens`: Sum of all tokens (input + output)
- `total_prompt_tokens`: Sum of all input tokens
- `total_completion_tokens`: Sum of all output tokens
- `avg_latency`: Average latency across all traces (in seconds)

**Notes:**
- Uses same filtering logic as list endpoint for consistency
- Returns zeros if no traces match the filters
- Supports both GET and POST methods (POST for advanced filtering)
- Efficient aggregation without loading individual trace data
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

Exports experiment spans to CSV/Excel format. The export is processed asynchronously and a download link is sent to your email.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `experiment_id` *string* **required**: The ID of the experiment to export spans from.


## Query Parameters


- `export` *string* **required**: Set to `1` or `true` to trigger export.


- `page` *integer* **required**: Page number (default: 1).


- `page_size` *integer* **required**: Number of results per page (default: 100).


- `sort_by` *string* **required**: Sort field (e.g., "-cost", "-start_time", "name").


- `start_time` *string* **required**: Filter start time (ISO format).


- `end_time` *string* **required**: Filter end time (ISO format).


## POST Request Body (Optional)

For advanced filtering, you can send a POST request with filters in the body:


```json Request
{
  "filters": [
    {
      "field": "status",
      "operator": "=",
      "value": "completed"
    },
    {
      "field": "comparison_key",
      "operator": "in",
      "value": ["key1", "key2"]
    }
  ]
}
```


## Examples


```python Python


experiment_id = "experiment_id_123"
url = f"https://api.respan.ai/api/v2/experiments/{experiment_id}/logs/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

# GET request with export parameter
params = {
    "export": "1",
    "start_time": "2025-01-01T00:00:00Z",
    "end_time": "2025-01-31T23:59:59Z"
}
response = requests.get(url, headers=headers, params=params)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/v2/experiments/{experiment_id}/logs/?export=1&start_time=2025-01-01T00:00:00Z&end_time=2025-01-31T23:59:59Z" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json 202 Accepted
{
  "message": "Exporting experiment logs. Check your email for the download link."
}
```


**Export Features:**
- Supports all filtering options (query params and POST body filters)
- Includes all trace data: input, output, metrics, metadata
- Async processing for large datasets
- Email notification with download link
- CSV and Excel format options

**Notes:**
- Export is processed asynchronously
- You will receive an email with the download link when the export is ready
- Large datasets may take several minutes to process
- All standard filtering parameters are supported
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
<details><summary><code>client.evaluators.<a href="/src/api/resources/evaluators/client/Client.ts">listEvaluators</a>() -> Respan.ListEvaluatorsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of evaluators for your organization.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

## Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | integer | Page number for pagination (default: 1) |
| `page_size` | integer | Number of items per page (default: 20) |
| `search` | string | Search evaluators by name or slug |
| `type` | string | Filter by evaluator type: `llm`, `human`, or `code` |
| `score_value_type` | string | Filter by score type: `numerical`, `boolean`, `categorical`, or `comment` |
| `starred` | boolean | Filter by starred status |
| `tags` | string | Filter by tags (comma-separated) |

## Examples

### Basic List Request


```python Python


url = "https://api.respan.ai/api/evaluators/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/evaluators/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


### With Filters and Pagination


```python Python


url = "https://api.respan.ai/api/evaluators/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

# Filter by type and score value type
params = {
    "type": "llm",
    "score_value_type": "numerical",
    "page": 1,
    "page_size": 10
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/evaluators/?type=llm&score_value_type=numerical&page=1&page_size=10" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


### Search Evaluators


```python Python


url = "https://api.respan.ai/api/evaluators/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

# Search by name or slug
params = {
    "search": "quality",
    "starred": True
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/evaluators/?search=quality&starred=true" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response

**Status: 200 OK**

```json
{
  "results": [
    {
      "id": "0f4325f9-55ef-4c20-8abe-376694419947",
      "name": "Response Quality Evaluator",
      "evaluator_slug": "response_quality_v1",
      "type": "llm",
      "score_value_type": "numerical",
      "eval_class": "",
      "description": "Evaluates response quality on a 1-5 scale",
      "created_by": {
        "first_name": "Respan",
        "last_name": "Team",
        "email": "admin@respan.ai"
      },
      "updated_by": {
        "first_name": "Respan",
        "last_name": "Team",
        "email": "admin@respan.ai"
      },
      "created_at": "2025-09-11T09:43:55.858321Z",
      "updated_at": "2025-09-11T09:43:55.858331Z",
      "custom_required_fields": [],
      "categorical_choices": null,
      "starred": false,
      "organization": 2,
      "tags": []
    },
    {
      "id": "cat-eval-123",
      "name": "Content Quality Assessment",
      "evaluator_slug": "content_quality_categorical",
      "type": "human",
      "score_value_type": "categorical",
      "eval_class": "",
      "description": "Human assessment of content quality with predefined categories",
      "created_by": {
        "first_name": "Respan",
        "last_name": "Team",
        "email": "admin@respan.ai"
      },
      "updated_by": {
        "first_name": "Respan",
        "last_name": "Team",
        "email": "admin@respan.ai"
      },
      "created_at": "2025-09-11T09:44:00.000000Z",
      "updated_at": "2025-09-11T09:44:00.000000Z",
      "custom_required_fields": [],
      "categorical_choices": [
        { "name": "Excellent", "value": 5 },
        { "name": "Good", "value": 4 },
        { "name": "Average", "value": 3 },
        { "name": "Poor", "value": 2 },
        { "name": "Very Poor", "value": 1 }
      ],
      "starred": false,
      "organization": 2,
      "tags": []
    },
    {
      "id": "bool-eval-456",
      "name": "Response Length Checker",
      "evaluator_slug": "length_checker_boolean",
      "type": "code",
      "score_value_type": "boolean",
      "eval_class": "",
      "description": "Checks if response meets minimum length requirement",
      "created_by": {
        "first_name": "Respan",
        "last_name": "Team",
        "email": "admin@respan.ai"
      },
      "updated_by": {
        "first_name": "Respan",
        "last_name": "Team",
        "email": "admin@respan.ai"
      },
      "created_at": "2025-09-11T09:45:00.000000Z",
      "updated_at": "2025-09-11T09:45:00.000000Z",
      "custom_required_fields": [],
      "categorical_choices": [],
      "starred": false,
      "organization": 2,
      "tags": ["automation", "validation"]
    }
  ],
  "count": 3,
  "previous": null,
  "next": null,
  "current_filters": {
    "type": null,
    "score_value_type": null,
    "search": null,
    "starred": null,
    "tags": null
  }
}
```

## Response Fields

### Evaluator Object

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique evaluator identifier |
| `name` | string | Display name of the evaluator |
| `evaluator_slug` | string | URL-friendly identifier |
| `type` | string | Evaluator type: `llm`, `human`, or `code` |
| `score_value_type` | string | Score format: `numerical`, `boolean`, `categorical`, or `comment` |
| `eval_class` | string | Pre-built template class (if used) |
| `description` | string | Description of the evaluator |
| `created_by` | object | User who created the evaluator |
| `updated_by` | object | User who last updated the evaluator |
| `created_at` | string | ISO timestamp of creation |
| `updated_at` | string | ISO timestamp of last update |
| `custom_required_fields` | array | Additional required fields |
| `categorical_choices` | array | Choices for categorical evaluators |
| `starred` | boolean | Whether the evaluator is starred |
| `organization` | integer | Organization ID |
| `tags` | array | Tags associated with the evaluator |

### Pagination Object

| Field | Type | Description |
|-------|------|-------------|
| `count` | integer | Total number of evaluators |
| `previous` | string | URL for previous page (null if first page) |
| `next` | string | URL for next page (null if last page) |
| `current_filters` | object | Currently applied filters |

## Error Responses

### 401 Unauthorized

```json
{
  "detail": "Your API key is invalid or expired, please check your API key at https://platform.respan.ai/platform/api/api-keys"
}
```

### 400 Bad Request

```json
{
  "detail": "Invalid filter parameter: type must be one of 'llm', 'human', 'code'"
}
```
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
await client.evaluators.listEvaluators();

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

**requestOptions:** `EvaluatorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.evaluators.<a href="/src/api/resources/evaluators/client/Client.ts">createEvaluator</a>({ ...params }) -> Respan.CreateEvaluatorResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new evaluator for your organization. You must specify `type` and `score_value_type`. The `eval_class` field is optional and only used for pre-built templates.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

## Evaluator Types and Score Value Types

### Evaluator Types (Required)

<Note>
**Important**: The evaluator `type` field now represents the primary interface/use case, but automation can be added independently via `llm_config` or `code_config`. This decouples the annotation method from the evaluator type.
</Note>

- **`llm`**: Primarily LLM-based evaluators (can also have code automation)
- **`human`**: Primarily human annotation-based (can have LLM or code automation for assistance)
- **`code`**: Primarily code-based evaluators (can also have LLM automation as fallback)

### Score Value Types (Required)

- **`numerical`**: Numeric scores (e.g., 1-5, 0.0-1.0)
- **`boolean`**: True/false or pass/fail evaluations
- **`percentage`**: 0-100 percentage scores (use decimals; 0.0–100.0)
- **`single_select`**: Choose exactly one option from predefined choices
- **`multi_select`**: Choose one or more options from predefined choices
- **`json`**: Structured JSON data for complex evaluations
- **`text`**: Text-based feedback and comments
- (Legacy) **`categorical`** and **`comment`** remain readable for older evaluators

### Pre-built Templates (Optional)

You can optionally use pre-built templates by specifying `eval_class`:

- **`respan_custom_llm`**: LLM-based evaluator with standard configuration
- **`custom_code`**: Code-based evaluator template

## Unified Evaluator Inputs

All evaluator runs now receive a single unified `inputs` object. This applies to all evaluator types (`llm`, `human`, `code`).

Structure:

```json
{
  "inputs": {
    "input": {},
    "output": {},
    "metrics": {},
    "metadata": {}
  }
}
```

- `input` (any JSON): The request/input to be evaluated.
- `output` (any JSON): The response/output being evaluated.
- `metrics` (object, optional): System-captured metrics (e.g., tokens, latency, cost).
- `metadata` (object, optional): Context and custom properties you pass; also logged.
- `llm_input` and `llm_output` (string, optional): Legacy convenience aliases.

## Required Fields

- **`name`** (string): Display name for the evaluator
- **`type`** (string): Evaluator type - `"llm"`, `"human"`, or `"code"`
- **`score_value_type`** (string): Score format - `"numerical"`, `"boolean"`, `"categorical"`, or `"comment"`

## Optional Fields

- **`evaluator_slug`** (string): Unique identifier (auto-generated if not provided)
- **`description`** (string): Description of the evaluator
- **`eval_class`** (string): Pre-built template to use (optional)
- **`configurations`** (object): Custom configuration based on evaluator type
- **`categorical_choices`** (array): Required when `score_value_type` is `"categorical"`

## New Format (Recommended)

<Note>
The new evaluator format uses clean, flat configuration fields instead of nested `configurations`. This format allows you to add **both LLM and code automation** to any evaluator type, decoupling the annotation method from the evaluator type.
</Note>

### New Top-Level Fields (All Optional)

| Field | Type | Description |
|-------|------|-------------|
| `score_config` | object | Score type configuration (shape varies by `score_value_type`) |
| `passing_conditions` | object | Passing conditions using universal filter format |
| `llm_config` | object | LLM automation config (if using LLM for scoring) |
| `code_config` | object | Code automation config (if using code for scoring) |

### Score Config Shapes

**Numerical/Percentage:**
```json
{
  "min_score": 0.0,
  "max_score": 5.0,
  "choices": [...]  // Optional discrete values
}
```

**Single/Multi Select:**
```json
{
  "choices": [
    {"name": "Professional", "value": "professional"},
    {"name": "Casual", "value": "casual"}
  ]
}
```

### LLM Config

```json
{
  "model": "gpt-4o-mini",
  "evaluator_definition": "Your prompt template with {{input}} and {{output}}",
  "scoring_rubric": "Scoring instructions",
  "temperature": 0.1,
  "max_tokens": 200
}
```

Available LLM config fields (all optional except `model` and `evaluator_definition`):
- Core: `model`, `stream`
- Sampling: `temperature`, `top_p`, `max_tokens`, `max_completion_tokens`
- Penalties: `frequency_penalty`, `presence_penalty`, `stop`
- Formatting: `response_format`, `verbosity`
- Tools: `tools`, `tool_choice`, `parallel_tool_calls`

### Code Config

```json
{
  "eval_code_snippet": "def main(eval_inputs):\n    return 1 if 'success' in eval_inputs.get('output', '') else 0"
}
```

### Passing Conditions

Uses the universal filter format. Example:
```json
{
  "primary_score": {
    "operator": "gte",
    "value": 3
  }
}
```

For complete details, see the [Filters API Reference](/api-reference/reference/filters-api-reference).

## Legacy Format (Still Supported)

The legacy `configurations` format remains fully functional for backward compatibility.

### Configuration Fields by Type

**For `type: "llm"` evaluators:**

- `evaluator_definition` (string): The evaluation prompt/instruction. **Must include `{{input}}` and `{{output}}` template variables**. Legacy `{{llm_input}}` and `{{llm_output}}` are also supported for backward compatibility.
- `scoring_rubric` (string): Description of the scoring criteria
- `llm_engine` (string): LLM model to use (e.g., "gpt-4o-mini", "gpt-4o")
- `model_options` (object, optional): LLM parameters like temperature, max_tokens
- `min_score` (number, optional): Minimum possible score
- `max_score` (number, optional): Maximum possible score
- `passing_score` (number, optional): Score threshold for passing

**For `type: "code"` evaluators:**

- `eval_code_snippet` (string): Python code with `main(eval_inputs)` function that returns the score

**For `type: "human"` evaluators:**

- No specific configuration fields required
- Use `categorical_choices` field when `score_value_type` is `"single_select"` or `"multi_select"`

**For `score_value_type: "single_select" | "multi_select"`:**

- `categorical_choices` (array): List of choice objects with `name` and `value` properties
  ```json
  [
    { "name": "Excellent", "value": 5 },
    { "name": "Good", "value": 4 }
  ]
  ```

## Examples

### New Format Examples

#### LLM Evaluator with Automation (Numerical)


```python Python


url = "https://api.respan.ai/api/evaluators/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "name": "Response Quality",
    "evaluator_slug": "response_quality_v2",
    "score_value_type": "numerical",
    "score_config": {
        "min_score": 1,
        "max_score": 5,
        "choices": [
            {"name": "Poor", "value": 1},
            {"name": "Fair", "value": 2},
            {"name": "Good", "value": 3},
            {"name": "Great", "value": 4},
            {"name": "Excellent", "value": 5}
        ]
    },
    "passing_conditions": {
        "primary_score": {
            "operator": "gte",
            "value": 3
        }
    },
    "llm_config": {
        "model": "gpt-4o-mini",
        "evaluator_definition": "Rate the quality of this response:\n<input>{{input}}</input>\n<output>{{output}}</output>",
        "scoring_rubric": "1=Poor, 5=Excellent",
        "temperature": 0.1
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/evaluators/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Response Quality",
    "score_value_type": "numerical",
    "score_config": {
      "min_score": 1,
      "max_score": 5
    },
    "passing_conditions": {
      "primary_score": {
        "operator": "gte",
        "value": 3
      }
    },
    "llm_config": {
      "model": "gpt-4o-mini",
      "evaluator_definition": "Rate the quality:\n<input>{{input}}</input>\n<output>{{output}}</output>",
      "temperature": 0.1
    }
  }'
```


#### Human Evaluator with LLM Assistance

<Note>
This shows how a **human** evaluator can have LLM automation for suggested scoring, decoupling annotation method from evaluator type.
</Note>


```python Python
data = {
    "name": "Human Review with AI Assistance",
    "evaluator_slug": "human_ai_assist_v1",
    "type": "human",
    "score_value_type": "numerical",
    "score_config": {"min_score": 1, "max_score": 5},
    "llm_config": {
        "model": "gpt-4o-mini",
        "evaluator_definition": "Suggest a quality score for this response",
        "temperature": 0.1
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/evaluators/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Human Review with AI Assistance",
    "type": "human",
    "score_value_type": "numerical",
    "score_config": {"min_score": 1, "max_score": 5},
    "llm_config": {
      "model": "gpt-4o-mini",
      "evaluator_definition": "Suggest a quality score"
    }
  }'
```


#### Code Evaluator (Boolean)


```python Python
data = {
    "name": "Length Check",
    "evaluator_slug": "length_check_v1",
    "score_value_type": "boolean",
    "description": "Checks if response is longer than 10 characters",
    "code_config": {
        "eval_code_snippet": "def main(eval_inputs):\n    output = eval_inputs.get('output', '')\n    return len(str(output)) > 10"
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/evaluators/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Length Check",
    "score_value_type": "boolean",
    "code_config": {
      "eval_code_snippet": "def main(eval_inputs):\n    return len(str(eval_inputs.get(\"output\", \"\"))) > 10"
    }
  }'
```


#### Single Select Evaluator with LLM


```python Python
data = {
    "name": "Tone Classifier",
    "score_value_type": "single_select",
    "score_config": {
        "choices": [
            {"name": "Professional", "value": "professional"},
            {"name": "Casual", "value": "casual"},
            {"name": "Formal", "value": "formal"}
        ]
    },
    "llm_config": {
        "model": "gpt-4o-mini",
        "evaluator_definition": "Classify the tone of this response"
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/evaluators/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Tone Classifier",
    "score_value_type": "single_select",
    "score_config": {
      "choices": [
        {"name": "Professional", "value": "professional"},
        {"name": "Casual", "value": "casual"}
      ]
    },
    "llm_config": {
      "model": "gpt-4o-mini",
      "evaluator_definition": "Classify the tone"
    }
  }'
```


### Legacy Format Examples

#### Custom LLM Evaluator (Numerical)


```python Python


url = "https://api.respan.ai/api/evaluators/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "name": "Response Quality Evaluator",
    "evaluator_slug": "response_quality_v1",
    "type": "llm",
    "score_value_type": "numerical",
    "description": "Evaluates response quality on a 1-5 scale",
    "configurations": {
        "evaluator_definition": "Rate the response quality based on accuracy, relevance, and completeness.\n<llm_input>{{llm_input}}</llm_input>\n<llm_output>{{llm_output}}</llm_output>",
        "scoring_rubric": "1=Poor, 2=Fair, 3=Good, 4=Very Good, 5=Excellent",
        "llm_engine": "gpt-4o-mini",
        "model_options": {
            "temperature": 0.1,
            "max_tokens": 200
        },
        "min_score": 1.0,
        "max_score": 5.0,
        "passing_score": 3.0
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/evaluators/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Response Quality Evaluator",
    "evaluator_slug": "response_quality_v1",
    "type": "llm",
    "score_value_type": "numerical",
    "description": "Evaluates response quality on a 1-5 scale",
    "configurations": {
      "evaluator_definition": "Rate the response quality based on accuracy, relevance, and completeness.\n<llm_input>{{llm_input}}</llm_input>\n<llm_output>{{llm_output}}</llm_output>",
      "scoring_rubric": "1=Poor, 2=Fair, 3=Good, 4=Very Good, 5=Excellent",
      "llm_engine": "gpt-4o-mini",
      "min_score": 1.0,
      "max_score": 5.0,
      "passing_score": 3.0
    }
  }'
```


### Human Categorical Evaluator


```python Python
data = {
    "name": "Content Quality Assessment",
    "evaluator_slug": "content_quality_categorical",
    "type": "human",
    "score_value_type": "categorical",
    "description": "Human assessment of content quality with predefined categories",
    "categorical_choices": [
        { "name": "Excellent", "value": 5 },
        { "name": "Good", "value": 4 },
        { "name": "Average", "value": 3 },
        { "name": "Poor", "value": 2 },
        { "name": "Very Poor", "value": 1 }
    ]
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/evaluators/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Content Quality Assessment",
    "evaluator_slug": "content_quality_categorical",
    "type": "human",
    "score_value_type": "categorical",
    "description": "Human assessment of content quality with predefined categories",
    "categorical_choices": [
      { "name": "Excellent", "value": 5 },
      { "name": "Good", "value": 4 },
      { "name": "Average", "value": 3 },
      { "name": "Poor", "value": 2 },
      { "name": "Very Poor", "value": 1 }
    ]
  }'
```


### Code-based Boolean Evaluator


```python Python
data = {
    "name": "Response Length Checker",
    "evaluator_slug": "length_checker_boolean",
    "type": "code",
    "score_value_type": "boolean",
    "description": "Checks if response meets minimum length requirement",
    "configurations": {
        "eval_code_snippet": "def evaluate(llm_input, llm_output, **kwargs):\n    '''\n    Check if response meets minimum length requirement\n    Returns True if length >= 50 characters, False otherwise\n    '''\n    if not llm_output:\n        return False\n    \n    return len(llm_output.strip()) >= 50"
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/evaluators/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Response Length Checker",
    "evaluator_slug": "length_checker_boolean",
    "type": "code",
    "score_value_type": "boolean",
    "description": "Checks if response meets minimum length requirement",
    "configurations": {
      "eval_code_snippet": "def evaluate(llm_input, llm_output, **kwargs):\n    if not llm_output:\n        return False\n    return len(llm_output.strip()) >= 50"
    }
  }'
```


### LLM Boolean Evaluator


```python Python
data = {
    "name": "LLM Factual Accuracy Check",
    "evaluator_slug": "llm_factual_accuracy",
    "type": "llm",
    "score_value_type": "boolean",
    "description": "LLM-based evaluator that checks if response is factually accurate",
    "configurations": {
        "evaluator_definition": "Determine if the response is factually accurate and contains no misinformation.\n<llm_input>{{llm_input}}</llm_input>\n<llm_output>{{llm_output}}</llm_output>",
        "scoring_rubric": "Return True if factually accurate, False if contains errors or misinformation",
        "llm_engine": "gpt-4o-mini"
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/evaluators/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "LLM Factual Accuracy Check",
    "evaluator_slug": "llm_factual_accuracy",
    "type": "llm",
    "score_value_type": "boolean",
    "description": "LLM-based evaluator that checks if response is factually accurate",
    "configurations": {
      "evaluator_definition": "Determine if the response is factually accurate and contains no misinformation.\n<llm_input>{{llm_input}}</llm_input>\n<llm_output>{{llm_output}}</llm_output>",
      "scoring_rubric": "Return True if factually accurate, False if contains errors or misinformation",
      "llm_engine": "gpt-4o-mini"
    }
  }'
```


### Using Pre-built Template


```python Python
data = {
    "name": "Template-based LLM Evaluator",
    "evaluator_slug": "template_llm_eval",
    "type": "llm",
    "score_value_type": "numerical",
    "eval_class": "respan_custom_llm",
    "description": "Uses pre-built LLM evaluator template",
    "configurations": {
        "evaluator_definition": "Evaluate response accuracy and helpfulness.\n<llm_input>{{llm_input}}</llm_input>\n<llm_output>{{llm_output}}</llm_output>",
        "scoring_rubric": "Score from 1-10 based on accuracy and helpfulness",
        "llm_engine": "gpt-4o",
        "min_score": 1.0,
        "max_score": 10.0
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/evaluators/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Template-based LLM Evaluator",
    "evaluator_slug": "template_llm_eval",
    "type": "llm",
    "score_value_type": "numerical",
    "eval_class": "respan_custom_llm",
    "description": "Uses pre-built LLM evaluator template",
    "configurations": {
      "evaluator_definition": "Evaluate response accuracy and helpfulness.\n<llm_input>{{llm_input}}</llm_input>\n<llm_output>{{llm_output}}</llm_output>",
      "scoring_rubric": "Score from 1-10 based on accuracy and helpfulness",
      "llm_engine": "gpt-4o",
      "min_score": 1.0,
      "max_score": 10.0
    }
  }'
```


## Response

**Status: 201 Created**

```json
{
  "id": "0f4325f9-55ef-4c20-8abe-376694419947",
  "name": "Response Quality Evaluator",
  "evaluator_slug": "response_quality_v1",
  "type": "llm",
  "score_value_type": "numerical",
  "eval_class": "",
  "description": "Evaluates response quality on a 1-5 scale",
  "configurations": {
    "evaluator_definition": "Rate the response quality based on accuracy, relevance, and completeness.\n<llm_input>{{llm_input}}</llm_input>\n<llm_output>{{llm_output}}</llm_output>",
    "scoring_rubric": "1=Poor, 2=Fair, 3=Good, 4=Very Good, 5=Excellent",
    "llm_engine": "gpt-4o-mini",
    "model_options": {
      "temperature": 0.1,
      "max_tokens": 200
    },
    "min_score": 1.0,
    "max_score": 5.0,
    "passing_score": 3.0
  },
  "created_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "updated_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "created_at": "2025-09-11T09:43:55.858321Z",
  "updated_at": "2025-09-11T09:43:55.858331Z",
  "custom_required_fields": [],
  "categorical_choices": null,
  "starred": false,
  "tags": []
}
```

## Error Responses

### 400 Bad Request

```json
{
  "configurations": [
    "Configuration validation failed: 1 validation error for RespanCustomLLMEvaluatorType\nscoring_rubric\n  Input should be a valid string [type=string_type, input_value=None, input_type=NoneType]"
  ]
}
```

### 401 Unauthorized

```json
{
  "detail": "Your API key is invalid or expired, please check your API key at https://platform.respan.ai/platform/api/api-keys"
}
```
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
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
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

Retrieves detailed information about a specific evaluator, including full configuration.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

## Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `evaluator_id` | string | The unique ID of the evaluator |

## Examples


```python Python


evaluator_id = "0f4325f9-55ef-4c20-8abe-376694419947"
url = f"https://api.respan.ai/api/evaluators/{evaluator_id}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/evaluators/0f4325f9-55ef-4c20-8abe-376694419947/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response

**Status: 200 OK**

### LLM Evaluator Response (New Format)

```json
{
  "id": "0f4325f9-55ef-4c20-8abe-376694419947",
  "name": "Response Quality Evaluator",
  "evaluator_slug": "response_quality_v2",
  "type": "llm",
  "score_value_type": "numerical",
  "eval_class": "",
  "description": "Evaluates response quality on a 1-5 scale",
  "score_config": {
    "min_score": 1,
    "max_score": 5,
    "choices": [
      {"name": "Poor", "value": 1},
      {"name": "Fair", "value": 2},
      {"name": "Good", "value": 3},
      {"name": "Great", "value": 4},
      {"name": "Excellent", "value": 5}
    ]
  },
  "passing_conditions": {
    "primary_score": {
      "operator": "gte",
      "value": 3
    }
  },
  "llm_config": {
    "model": "gpt-4o-mini",
    "evaluator_definition": "Rate the quality:\n<input>{{input}}</input>\n<output>{{output}}</output>",
    "scoring_rubric": "1=Poor, 5=Excellent",
    "temperature": 0.1,
    "max_tokens": 200
  },
  "code_config": null,
  "configurations": {},
  "created_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "updated_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "created_at": "2025-09-11T09:43:55.858321Z",
  "updated_at": "2025-09-11T09:43:55.858331Z",
  "custom_required_fields": [],
  "categorical_choices": null,
  "starred": false,
  "organization": 2,
  "tags": []
}
```

### LLM Evaluator Response (Legacy Format)

```json
{
  "id": "0f4325f9-legacy",
  "name": "Response Quality Evaluator (Legacy)",
  "evaluator_slug": "response_quality_v1",
  "type": "llm",
  "score_value_type": "numerical",
  "eval_class": "",
  "description": "Evaluates response quality on a 1-5 scale",
  "configurations": {
    "evaluator_definition": "Rate the response quality based on accuracy, relevance, and completeness.\n<llm_input>{{llm_input}}</llm_input>\n<llm_output>{{llm_output}}</llm_output>",
    "scoring_rubric": "1=Poor, 2=Fair, 3=Good, 4=Very Good, 5=Excellent",
    "llm_engine": "gpt-4o-mini",
    "model_options": {
      "temperature": 0.1,
      "max_tokens": 200
    },
    "min_score": 1.0,
    "max_score": 5.0,
    "passing_score": 3.0
  },
  "score_config": null,
  "passing_conditions": null,
  "llm_config": null,
  "code_config": null,
  "created_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "updated_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "created_at": "2025-09-11T09:43:55.858321Z",
  "updated_at": "2025-09-11T09:43:55.858331Z",
  "custom_required_fields": [],
  "categorical_choices": null,
  "starred": false,
  "organization": 2,
  "tags": []
}
```

### Human Evaluator with LLM Assistance (New Format)

<Note>
This example shows how a **human** evaluator can have LLM automation configured, demonstrating the decoupling of annotation method from evaluator type.
</Note>

```json
{
  "id": "human-llm-123",
  "name": "Human Review with AI Assistance",
  "evaluator_slug": "human_ai_assist_v1",
  "type": "human",
  "score_value_type": "numerical",
  "eval_class": "",
  "description": "Human review with LLM-suggested scores",
  "score_config": {
    "min_score": 1,
    "max_score": 5
  },
  "passing_conditions": {
    "primary_score": {
      "operator": "gte",
      "value": 3
    }
  },
  "llm_config": {
    "model": "gpt-4o-mini",
    "evaluator_definition": "Suggest a quality score for this response",
    "temperature": 0.1
  },
  "code_config": null,
  "configurations": {},
  "categorical_choices": null,
  "created_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "updated_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "created_at": "2025-09-11T09:44:00.000000Z",
  "updated_at": "2025-09-11T09:44:00.000000Z",
  "custom_required_fields": [],
  "starred": false,
  "organization": 2,
  "tags": []
}
```

### Human Single-Select Evaluator Response (Legacy Format)

```json
{
  "id": "cat-eval-123",
  "name": "Content Quality Assessment",
  "evaluator_slug": "content_quality_categorical",
  "type": "human",
  "score_value_type": "single_select",
  "eval_class": "",
  "description": "Human assessment of content quality with predefined categories",
  "configurations": {},
  "score_config": null,
  "passing_conditions": null,
  "llm_config": null,
  "code_config": null,
  "categorical_choices": [
    { "name": "Excellent", "value": 5 },
    { "name": "Good", "value": 4 },
    { "name": "Average", "value": 3 },
    { "name": "Poor", "value": 2 },
    { "name": "Very Poor", "value": 1 }
  ],
  "created_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "updated_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "created_at": "2025-09-11T09:44:00.000000Z",
  "updated_at": "2025-09-11T09:44:00.000000Z",
  "custom_required_fields": [],
  "starred": false,
  "organization": 2,
  "tags": []
}
```

### Code Evaluator Response (New Format)

```json
{
  "id": "bool-eval-456",
  "name": "Length Check",
  "evaluator_slug": "length_check_v1",
  "type": "code",
  "score_value_type": "boolean",
  "eval_class": "",
  "description": "Checks if response is longer than 10 characters",
  "score_config": {},
  "passing_conditions": null,
  "llm_config": null,
  "code_config": {
    "eval_code_snippet": "def main(eval_inputs):\n    output = eval_inputs.get('output', '')\n    return len(str(output)) > 10"
  },
  "configurations": {},
  "categorical_choices": [],
  "created_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "updated_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "created_at": "2025-09-11T09:45:00.000000Z",
  "updated_at": "2025-09-11T09:45:00.000000Z",
  "custom_required_fields": [],
  "starred": false,
  "organization": 2,
  "tags": ["automation", "validation"]
}
```

## Response Fields

<Note>
**New Format**: Evaluators now include `score_config`, `passing_conditions`, `llm_config`, and `code_config` fields. These allow any evaluator type to have both LLM and code automation configured, decoupling annotation method from evaluator type.
</Note>

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique evaluator identifier |
| `name` | string | Display name of the evaluator |
| `evaluator_slug` | string | URL-friendly identifier |
| `type` | string | Evaluator type: `llm`, `human`, or `code` |
| `score_value_type` | string | Score format: `numerical`, `boolean`, `percentage`, `single_select`, `multi_select`, `json`, `text` |
| `eval_class` | string | Pre-built template class (if used) |
| `description` | string | Description of the evaluator |
| `score_config` | object | **New**: Score type configuration (min/max, choices, etc.) |
| `passing_conditions` | object | **New**: Passing conditions using universal filter format |
| `llm_config` | object | **New**: LLM automation config (if configured) |
| `code_config` | object | **New**: Code automation config (if configured) |
| `configurations` | object | Legacy type-specific configuration settings |
| `categorical_choices` | array | Legacy choices (use `score_config.choices` in new format) |
| `created_by` | object | User who created the evaluator |
| `updated_by` | object | User who last updated the evaluator |
| `created_at` | string | ISO timestamp of creation |
| `updated_at` | string | ISO timestamp of last update |
| `custom_required_fields` | array | Additional required fields |
| `starred` | boolean | Whether the evaluator is starred |
| `organization` | integer | Organization ID |
| `tags` | array | Tags associated with the evaluator |

## Configuration Fields by Type (Legacy)

### LLM Evaluators (`type: "llm"`)

| Field | Type | Description |
|-------|------|-------------|
| `evaluator_definition` | string | The evaluation prompt/instruction with template variables |
| `scoring_rubric` | string | Description of the scoring criteria |
| `llm_engine` | string | LLM model to use (e.g., "gpt-4o-mini", "gpt-4o") |
| `model_options` | object | LLM parameters like temperature, max_tokens |
| `min_score` | number | Minimum possible score |
| `max_score` | number | Maximum possible score |
| `passing_score` | number | Score threshold for passing |

### Code Evaluators (`type: "code"`)

| Field | Type | Description |
|-------|------|-------------|
| `eval_code_snippet` | string | Python code with evaluate() function |

### Human Evaluators (`type: "human"`)

- No specific configuration fields
- Use `categorical_choices` field when `score_value_type` is `"categorical"`

## Error Responses

### 404 Not Found

```json
{
  "detail": "Not found."
}
```

### 401 Unauthorized

```json
{
  "detail": "Your API key is invalid or expired, please check your API key at https://platform.respan.ai/platform/api/api-keys"
}
```

### 403 Forbidden

```json
{
  "detail": "You do not have permission to access this evaluator."
}
```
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

<details><summary><code>client.evaluators.<a href="/src/api/resources/evaluators/client/Client.ts">deleteEvaluator</a>({ ...params }) -> Respan.DeleteEvaluatorResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes an evaluator from your organization.

<Warning>
**This action is irreversible.** Once an evaluator is deleted, it cannot be recovered. Make sure you want to permanently remove this evaluator before proceeding.
</Warning>

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

## Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `evaluator_id` | string | The unique ID of the evaluator to delete |

## Important Considerations

### Impact on Existing Scores

- **Existing scores will remain**: Scores that have already been created using this evaluator will not be deleted
- **Score references**: Existing scores will maintain their reference to the deleted evaluator ID
- **Historical data**: All historical evaluation data remains accessible

### Impact on Running Evaluations

- **Active evaluations**: Any currently running evaluations using this evaluator may fail
- **Scheduled evaluations**: Future scheduled evaluations using this evaluator will fail
- **API integrations**: Applications using this evaluator ID will receive 404 errors

### Best Practices

1. **Check dependencies**: Ensure no active integrations are using this evaluator
2. **Export configurations**: Save evaluator configurations before deletion if you might need them later
3. **Update integrations**: Update any code or configurations that reference this evaluator
4. **Consider archiving**: Instead of deleting, consider marking the evaluator as inactive or archived

## Examples


```python Python


evaluator_id = "0f4325f9-55ef-4c20-8abe-376694419947"
url = f"https://api.respan.ai/api/evaluators/{evaluator_id}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

# Confirm deletion before proceeding
confirm = input(f"Are you sure you want to delete evaluator {evaluator_id}? (yes/no): ")
if confirm.lower() == 'yes':
    response = requests.delete(url, headers=headers)
    if response.status_code == 204:
        print("Evaluator deleted successfully")
    else:
        print(f"Error: {response.status_code} - {response.text}")
else:
    print("Deletion cancelled")
```

```bash cURL
curl -X DELETE "https://api.respan.ai/api/evaluators/0f4325f9-55ef-4c20-8abe-376694419947/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

```javascript JavaScript
const evaluatorId = "0f4325f9-55ef-4c20-8abe-376694419947";
const url = `https://api.respan.ai/api/evaluators/${evaluatorId}/`;

const response = await fetch(url, {
  method: 'DELETE',
  headers: {
    'Authorization': 'Bearer YOUR_API_KEY'
  }
});

if (response.status === 204) {
  console.log('Evaluator deleted successfully');
} else {
  console.error('Failed to delete evaluator:', response.statusText);
}
```


## Response

**Status: 204 No Content**

Successful deletion returns an empty response body with status code 204.

```
(Empty response body)
```

## Pre-deletion Checklist

Before deleting an evaluator, consider the following:

### 1. Check Active Usage

```python Python
# Example: Check if evaluator is being used in recent scores

from datetime import datetime, timedelta

evaluator_id = "your-evaluator-id"
scores_url = "https://api.respan.ai/api/scores/"
headers = {"Authorization": "Bearer YOUR_API_KEY"}

# Check for scores created in the last 30 days
thirty_days_ago = (datetime.now() - timedelta(days=30)).isoformat()
params = {
    "evaluator_id": evaluator_id,
    "created_at__gte": thirty_days_ago
}

response = requests.get(scores_url, headers=headers, params=params)
scores = response.json()

if scores.get('count', 0) > 0:
    print(f"Warning: This evaluator has {scores['count']} scores in the last 30 days")
    print("Consider the impact before deletion")
else:
    print("No recent scores found for this evaluator")
```

### 2. Export Evaluator Configuration

```python Python
# Example: Export evaluator configuration before deletion


evaluator_id = "your-evaluator-id"
url = f"https://api.respan.ai/api/evaluators/{evaluator_id}/"
headers = {"Authorization": "Bearer YOUR_API_KEY"}

# Get evaluator details
response = requests.get(url, headers=headers)
evaluator = response.json()

# Save to file
with open(f"evaluator_backup_{evaluator_id}.json", "w") as f:
    json.dump(evaluator, f, indent=2)

print(f"Evaluator configuration saved to evaluator_backup_{evaluator_id}.json")
```

### 3. Update Integration Code

Ensure you update any code that references the evaluator:

```python Python
# Before deletion, update your application code
# Replace hardcoded evaluator IDs with new ones

# OLD CODE:
# evaluator_id = "0f4325f9-55ef-4c20-8abe-376694419947"  # This will be deleted

# NEW CODE:
evaluator_id = "new-evaluator-id-here"  # Use replacement evaluator
```

## Error Responses

### 404 Not Found

```json
{
  "detail": "Not found."
}
```

### 401 Unauthorized

```json
{
  "detail": "Your API key is invalid or expired, please check your API key at https://platform.respan.ai/platform/api/api-keys"
}
```

### 403 Forbidden

```json
{
  "detail": "You do not have permission to delete this evaluator."
}
```

### 409 Conflict

```json
{
  "detail": "Cannot delete evaluator: it is currently being used in active evaluations. Please wait for evaluations to complete or cancel them before deletion."
}
```

## Recovery Options

### If You Accidentally Deleted an Evaluator

Since deletion is permanent, you have these options:

1. **Recreate from backup**: If you exported the configuration, recreate the evaluator
2. **Contact support**: For critical evaluators, contact Respan support immediately
3. **Check version control**: If evaluator configurations are in your codebase

### Recreating a Deleted Evaluator

```python Python
# Example: Recreate evaluator from backup


# Load backup configuration
with open("evaluator_backup_old-id.json", "r") as f:
    backup_config = json.load(f)

# Prepare creation payload (remove read-only fields)
create_payload = {
    "name": backup_config["name"],
    "type": backup_config["type"],
    "score_value_type": backup_config["score_value_type"],
    "description": backup_config["description"],
    "configurations": backup_config["configurations"],
    "categorical_choices": backup_config.get("categorical_choices"),
    "tags": backup_config.get("tags", [])
}

# Create new evaluator
url = "https://api.respan.ai/api/evaluators/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

response = requests.post(url, headers=headers, json=create_payload)
new_evaluator = response.json()

print(f"New evaluator created with ID: {new_evaluator['id']}")
print("Remember to update your integration code with the new ID")
```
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

Updates specific fields of an evaluator. Supports partial updates of configuration fields.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

## Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `evaluator_id` | string | The unique ID of the evaluator to update |

## Request Body

<Note>
**New Format**: You can now update `score_config`, `passing_conditions`, `llm_config`, and `code_config` fields to add or modify automation for any evaluator type.
</Note>

You can update any of the following fields. Only provide the fields you want to update:

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Display name for the evaluator |
| `description` | string | Description of what the evaluator does |
| `score_config` | object | **New**: Score type configuration (min/max, choices, etc.) |
| `passing_conditions` | object | **New**: Passing conditions using universal filter format |
| `llm_config` | object | **New**: LLM automation config |
| `code_config` | object | **New**: Code automation config |
| `configurations` | object | Legacy type-specific configuration settings |
| `categorical_choices` | array | Legacy choices (use `score_config.choices` in new format) |
| `custom_required_fields` | array | Additional required fields |
| `starred` | boolean | Whether the evaluator is starred |
| `tags` | array | Tags for organization |

**Note:** Configuration fields are merged with existing values. Non-null values take precedence over existing null values.

## Examples

### New Format: Add LLM Config to Existing Evaluator

<Note>
This example shows adding LLM automation to any evaluator type, demonstrating the decoupling of annotation method from evaluator type.
</Note>


```python Python


evaluator_id = "0f4325f9-55ef-4c20-8abe-376694419947"
url = f"https://api.respan.ai/api/evaluators/{evaluator_id}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

# Add LLM automation to an existing evaluator
data = {
    "llm_config": {
        "model": "gpt-4o-mini",
        "evaluator_definition": "Rate the quality:\n<input>{{input}}</input>\n<output>{{output}}</output>",
        "scoring_rubric": "1=Poor, 5=Excellent",
        "temperature": 0.1,
        "max_tokens": 200
    },
    "passing_conditions": {
        "primary_score": {
            "operator": "gte",
            "value": 3
        }
    }
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/evaluators/0f4325f9-55ef-4c20-8abe-376694419947/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "llm_config": {
      "model": "gpt-4o-mini",
      "evaluator_definition": "Rate the quality:\n<input>{{input}}</input>\n<output>{{output}}</output>",
      "temperature": 0.1
    }
  }'
```


### New Format: Add Code Config to Existing Evaluator


```python Python
# Add code automation to an existing evaluator
data = {
    "code_config": {
        "eval_code_snippet": "def main(eval_inputs):\n    output = eval_inputs.get('output', '')\n    return len(str(output)) > 10"
    }
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/evaluators/0f4325f9-55ef-4c20-8abe-376694419947/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "code_config": {
      "eval_code_snippet": "def main(eval_inputs):\n    return len(str(eval_inputs.get(\"output\", \"\"))) > 10"
    }
  }'
```


### New Format: Update Score Config


```python Python
# Update score configuration
data = {
    "score_config": {
        "min_score": 0,
        "max_score": 10,
        "choices": [
            {"name": "Poor", "value": 0},
            {"name": "Average", "value": 5},
            {"name": "Excellent", "value": 10}
        ]
    }
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/evaluators/0f4325f9-55ef-4c20-8abe-376694419947/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "score_config": {
      "min_score": 0,
      "max_score": 10
    }
  }'
```


### Legacy Format: Update LLM Evaluator Configuration


```python Python


evaluator_id = "0f4325f9-55ef-4c20-8abe-376694419947"
url = f"https://api.respan.ai/api/evaluators/{evaluator_id}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

# Update scoring rubric and passing score
data = {
    "configurations": {
        "scoring_rubric": "Updated: 1=Very Poor, 2=Poor, 3=Fair, 4=Good, 5=Excellent",
        "passing_score": 4.0
    }
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/evaluators/0f4325f9-55ef-4c20-8abe-376694419947/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "configurations": {
      "scoring_rubric": "Updated: 1=Very Poor, 2=Poor, 3=Fair, 4=Good, 5=Excellent",
      "passing_score": 4.0
    }
  }'
```


### Update Name and Description


```python Python
data = {
    "name": "Enhanced Response Quality Evaluator",
    "description": "Advanced evaluator for response quality assessment with updated criteria"
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/evaluators/0f4325f9-55ef-4c20-8abe-376694419947/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Enhanced Response Quality Evaluator",
    "description": "Advanced evaluator for response quality assessment with updated criteria"
  }'
```


### Update Categorical Choices


```python Python
# For categorical evaluators
categorical_evaluator_id = "cat-eval-123"
url = f"https://api.respan.ai/api/evaluators/{categorical_evaluator_id}/"

data = {
    "categorical_choices": [
        { "name": "Outstanding", "value": 5 },
        { "name": "Very Good", "value": 4 },
        { "name": "Good", "value": 3 },
        { "name": "Fair", "value": 2 },
        { "name": "Poor", "value": 1 }
    ]
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/evaluators/cat-eval-123/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "categorical_choices": [
      { "name": "Outstanding", "value": 5 },
      { "name": "Very Good", "value": 4 },
      { "name": "Good", "value": 3 },
      { "name": "Fair", "value": 2 },
      { "name": "Poor", "value": 1 }
    ]
  }'
```


### Update Code Evaluator


```python Python
# For code evaluators
code_evaluator_id = "bool-eval-456"
url = f"https://api.respan.ai/api/evaluators/{code_evaluator_id}/"

data = {
    "name": "Enhanced Length Checker",
    "configurations": {
        "eval_code_snippet": "def evaluate(llm_input, llm_output, **kwargs):\n    '''\n    Enhanced length checker with word count\n    Returns True if response has >= 10 words, False otherwise\n    '''\n    if not llm_output:\n        return False\n    \n    word_count = len(llm_output.strip().split())\n    return word_count >= 10"
    }
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/evaluators/bool-eval-456/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Enhanced Length Checker",
    "configurations": {
      "eval_code_snippet": "def evaluate(llm_input, llm_output, **kwargs):\n    if not llm_output:\n        return False\n    word_count = len(llm_output.strip().split())\n    return word_count >= 10"
    }
  }'
```


### Update Tags and Starred Status


```python Python
data = {
    "starred": True,
    "tags": ["quality", "assessment", "production"]
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/evaluators/0f4325f9-55ef-4c20-8abe-376694419947/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "starred": true,
    "tags": ["quality", "assessment", "production"]
  }'
```


### Update LLM Engine and Model Options


```python Python
data = {
    "configurations": {
        "llm_engine": "gpt-4o",
        "model_options": {
            "temperature": 0.2,
            "max_tokens": 300
        }
    }
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/evaluators/0f4325f9-55ef-4c20-8abe-376694419947/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "configurations": {
      "llm_engine": "gpt-4o",
      "model_options": {
        "temperature": 0.2,
        "max_tokens": 300
      }
    }
  }'
```


## Response

**Status: 200 OK**

Returns the updated evaluator object with all current field values:

```json
{
  "id": "0f4325f9-55ef-4c20-8abe-376694419947",
  "name": "Enhanced Response Quality Evaluator",
  "evaluator_slug": "response_quality_v1",
  "type": "llm",
  "score_value_type": "numerical",
  "eval_class": "",
  "description": "Advanced evaluator for response quality assessment with updated criteria",
  "configurations": {
    "evaluator_definition": "Rate the response quality based on accuracy, relevance, and completeness.\n<llm_input>{{llm_input}}</llm_input>\n<llm_output>{{llm_output}}</llm_output>",
    "scoring_rubric": "Updated: 1=Very Poor, 2=Poor, 3=Fair, 4=Good, 5=Excellent",
    "llm_engine": "gpt-4o",
    "model_options": {
      "temperature": 0.2,
      "max_tokens": 300
    },
    "min_score": 1.0,
    "max_score": 5.0,
    "passing_score": 4.0
  },
  "created_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "updated_by": {
    "first_name": "Respan",
    "last_name": "Team",
    "email": "admin@respan.ai"
  },
  "created_at": "2025-09-11T09:43:55.858321Z",
  "updated_at": "2025-09-11T10:15:22.123456Z",
  "custom_required_fields": [],
  "categorical_choices": null,
  "starred": true,
  "organization": 2,
  "tags": ["quality", "assessment", "production"]
}
```

## Configuration Update Rules

### Partial Configuration Updates

When updating `configurations`, the system performs a **merge operation**:

- Existing configuration fields are preserved unless explicitly overridden
- New fields are added to the configuration
- Setting a field to `null` removes it from the configuration
- Nested objects (like `model_options`) are completely replaced, not merged

### Example Configuration Merge

**Original Configuration:**
```json
{
  "evaluator_definition": "Original prompt",
  "scoring_rubric": "Original rubric",
  "llm_engine": "gpt-4o-mini",
  "min_score": 1.0,
  "max_score": 5.0
}
```

**Update Request:**
```json
{
  "configurations": {
    "scoring_rubric": "Updated rubric",
    "passing_score": 3.0
  }
}
```

**Resulting Configuration:**
```json
{
  "evaluator_definition": "Original prompt",
  "scoring_rubric": "Updated rubric",
  "llm_engine": "gpt-4o-mini",
  "min_score": 1.0,
  "max_score": 5.0,
  "passing_score": 3.0
}
```

## Error Responses

### 400 Bad Request

```json
{
  "configurations": [
    "Configuration validation failed: llm_engine 'invalid-model' is not supported"
  ]
}
```

### 401 Unauthorized

```json
{
  "detail": "Your API key is invalid or expired, please check your API key at https://platform.respan.ai/platform/api/api-keys"
}
```

### 403 Forbidden

```json
{
  "detail": "You do not have permission to update this evaluator."
}
```

### 404 Not Found

```json
{
  "detail": "Not found."
}
```

### 422 Unprocessable Entity

```json
{
  "categorical_choices": [
    "This field is required when score_value_type is 'categorical'."
  ]
}
```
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
    evaluator_id: "evaluator_id",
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

Executes an evaluator against provided input/output data for testing purposes. This endpoint allows you to test your evaluator configuration before using it in production.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

## Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `evaluator_id` | string | The unique ID of the evaluator to run |

## Unified Evaluator Inputs

All evaluator runs now receive a single unified `inputs` object. This applies to all evaluator types (`llm`, `human`, `code`). The same fields are also recorded and visible on the Scores page for every evaluation.

### Request Body Structure

```json
{
  "inputs": {
    "input": {},
    "output": {},
    "metrics": {},
    "metadata": {},
    "llm_input": "",
    "llm_output": ""
  }
}
```

### Field Descriptions

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `inputs` | object | Yes | The unified input object containing all evaluation data |
| `inputs.input` | any JSON | Yes | The request/input to be evaluated |
| `inputs.output` | any JSON | Yes | The response/output being evaluated |
| `inputs.metrics` | object | No | System-captured metrics (e.g., tokens, latency, cost) |
| `inputs.metadata` | object | No | Context and custom properties you pass; also logged |
| `inputs.llm_input` | string | No | Legacy convenience alias for input (maps to unified fields) |
| `inputs.llm_output` | string | No | Legacy convenience alias for output (maps to unified fields) |
| `generation_method` | string | No | Controls which automation method to use: `"auto"` (default), `"llm"`, `"code"` |

### Generation Method Options

<Note>
**New Feature**: The `generation_method` parameter allows you to control which automation is used, since evaluators can now have both LLM and code configs.
</Note>

- **`"auto"`** (default): Automatically selects the best available automation method in order: LLM → Code → Legacy config
- **`"llm"`**: Force use of LLM-based evaluation (requires `llm_config` to be configured)
- **`"code"`**: Force use of code-based evaluation (requires `code_config` to be configured)

**Note:** Human scoring is done through the UI/Scores API, not via this test/run endpoint.

**Notes:**
- These fields are stored with each evaluation and shown in the Scores page alongside the resulting score
- When running evaluators from LLM calls, `inputs` is auto-populated from the request/response and tracing data
- Legacy `{{llm_input}}`/`{{llm_output}}` placeholders remain supported and transparently map to the unified fields
- New templates should reference `{{input}}` and `{{output}}`

## Examples

### Test LLM Evaluator


```python Python


evaluator_id = "0f4325f9-55ef-4c20-8abe-376694419947"
url = f"https://api.respan.ai/api/evaluators/{evaluator_id}/run/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "inputs": {
        "input": "What is the capital of France?",
        "output": "The capital of France is Paris. It is located in the north-central part of the country and is known for its rich history, culture, and landmarks like the Eiffel Tower.",
        "metadata": {
            "context": "Geography question about European capitals",
            "user_id": "user_123",
            "session_id": "session_456"
        },
        "metrics": {
            "total_request_tokens": 23,
            "total_response_tokens": 45,
            "latency": 0.85,
            "cost": 0.0012
        }
    },
    "generation_method": "llm"  # Force LLM evaluation
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/evaluators/0f4325f9-55ef-4c20-8abe-376694419947/run/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": {
      "input": "What is the capital of France?",
      "output": "The capital of France is Paris. It is located in the north-central part of the country and is known for its rich history, culture, and landmarks like the Eiffel Tower.",
      "metadata": {
        "context": "Geography question about European capitals",
        "user_id": "user_123"
      },
      "metrics": {
        "total_request_tokens": 23,
        "total_response_tokens": 45,
        "latency": 0.85
      }
    },
    "generation_method": "llm"
  }'
```


### Test Code Evaluator


```python Python
# Test boolean code evaluator
code_evaluator_id = "bool-eval-456"
url = f"https://api.respan.ai/api/evaluators/{code_evaluator_id}/run/"

data = {
    "inputs": {
        "input": "Write a brief explanation of photosynthesis.",
        "output": "Photosynthesis is the process by which plants convert sunlight into energy.",
        "metadata": {
            "topic": "biology",
            "difficulty": "basic"
        }
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/evaluators/bool-eval-456/run/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": {
      "input": "Write a brief explanation of photosynthesis.",
      "output": "Photosynthesis is the process by which plants convert sunlight into energy.",
      "metadata": {
        "topic": "biology",
        "difficulty": "basic"
      }
    }
  }'
```


### Test Human Categorical Evaluator


```python Python
# Test categorical evaluator
categorical_evaluator_id = "cat-eval-123"
url = f"https://api.respan.ai/api/evaluators/{categorical_evaluator_id}/run/"

data = {
    "inputs": {
        "input": {
            "question": "Explain the benefits of renewable energy",
            "context": "Environmental science discussion"
        },
        "output": {
            "response": "Renewable energy sources like solar and wind power offer numerous benefits including reduced carbon emissions, energy independence, and long-term cost savings.",
            "confidence": 0.95
        },
        "metadata": {
            "evaluator_notes": "Well-structured response covering key points",
            "evaluation_criteria": ["accuracy", "completeness", "clarity"]
        }
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/evaluators/cat-eval-123/run/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": {
      "input": {
        "question": "Explain the benefits of renewable energy",
        "context": "Environmental science discussion"
      },
      "output": {
        "response": "Renewable energy sources offer numerous benefits including reduced carbon emissions and cost savings.",
        "confidence": 0.95
      },
      "metadata": {
        "evaluator_notes": "Well-structured response"
      }
    }
  }'
```


### Legacy Format Support


```python Python
# Legacy format still supported for backward compatibility
data = {
    "inputs": {
        "llm_input": "What is the capital of France?",
        "llm_output": "The capital of France is Paris.",
        "metadata": {
            "note": "Using legacy field names"
        }
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/evaluators/0f4325f9-55ef-4c20-8abe-376694419947/run/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": {
      "llm_input": "What is the capital of France?",
      "llm_output": "The capital of France is Paris."
    }
  }'
```


## Response

### LLM Evaluator Response

**Status: 200 OK**

```json
{
  "score": 4.5,
  "score_type": "numerical",
  "evaluator_id": "0f4325f9-55ef-4c20-8abe-376694419947",
  "evaluator_name": "Response Quality Evaluator",
  "evaluation_result": {
    "reasoning": "The response is accurate and provides good detail about Paris, including its location and notable landmarks. The answer is complete and well-structured.",
    "score": 4.5,
    "passed": true
  },
  "inputs": {
    "input": "What is the capital of France?",
    "output": "The capital of France is Paris. It is located in the north-central part of the country and is known for its rich history, culture, and landmarks like the Eiffel Tower.",
    "metadata": {
      "context": "Geography question about European capitals",
      "user_id": "user_123",
      "session_id": "session_456"
    },
    "metrics": {
      "total_request_tokens": 23,
      "total_response_tokens": 45,
      "latency": 0.85,
      "cost": 0.0012
    }
  },
  "execution_time": 1.23,
  "timestamp": "2025-09-11T10:30:45.123456Z"
}
```

### Code Evaluator Response

```json
{
  "score": true,
  "score_type": "boolean",
  "evaluator_id": "bool-eval-456",
  "evaluator_name": "Response Length Checker",
  "evaluation_result": {
    "result": true,
    "details": "Response meets minimum length requirement (15 words >= 10 words)"
  },
  "inputs": {
    "input": "Write a brief explanation of photosynthesis.",
    "output": "Photosynthesis is the process by which plants convert sunlight into energy.",
    "metadata": {
      "topic": "biology",
      "difficulty": "basic"
    }
  },
  "execution_time": 0.05,
  "timestamp": "2025-09-11T10:30:45.123456Z"
}
```

### Human Categorical Evaluator Response

```json
{
  "score": ["Good"],
  "score_type": "categorical",
  "evaluator_id": "cat-eval-123",
  "evaluator_name": "Content Quality Assessment",
  "evaluation_result": {
    "selected_choices": ["Good"],
    "choice_values": [4],
    "note": "This evaluator requires human annotation. The response structure is validated but no actual evaluation is performed."
  },
  "inputs": {
    "input": {
      "question": "Explain the benefits of renewable energy",
      "context": "Environmental science discussion"
    },
    "output": {
      "response": "Renewable energy sources like solar and wind power offer numerous benefits including reduced carbon emissions, energy independence, and long-term cost savings.",
      "confidence": 0.95
    },
    "metadata": {
      "evaluator_notes": "Well-structured response covering key points",
      "evaluation_criteria": ["accuracy", "completeness", "clarity"]
    }
  },
  "execution_time": 0.02,
  "timestamp": "2025-09-11T10:30:45.123456Z"
}
```

## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `score` | varies | The evaluation score (type depends on evaluator's `score_value_type`) |
| `score_type` | string | The type of score: `numerical`, `boolean`, `categorical`, or `comment` |
| `evaluator_id` | string | ID of the evaluator that was run |
| `evaluator_name` | string | Name of the evaluator that was run |
| `evaluation_result` | object | Detailed evaluation results and reasoning |
| `inputs` | object | The input data that was evaluated (echoed back) |
| `execution_time` | number | Time taken to execute the evaluation (in seconds) |
| `timestamp` | string | ISO timestamp of when the evaluation was performed |

## Score Types by Evaluator

### Numerical Evaluators
- **Score**: Number (e.g., `4.5`, `8.2`)
- **Range**: Defined by evaluator's `min_score` and `max_score`
- **Passing**: Determined by `passing_score` threshold

### Boolean Evaluators
- **Score**: Boolean (`true` or `false`)
- **Passing**: `true` = passed, `false` = failed

### Categorical Evaluators
- **Score**: Array of selected category names (e.g., `["Good", "Accurate"]`)
- **Values**: Corresponding numeric values from `categorical_choices`
- **Note**: Human evaluators return placeholder values for testing

### Comment Evaluators
- **Score**: String with detailed feedback
- **Content**: Varies based on evaluator configuration
- **Length**: Can be extensive for detailed feedback

## Error Responses

### 400 Bad Request

```json
{
  "detail": "Invalid input format: 'inputs' field is required"
}
```

### 401 Unauthorized

```json
{
  "detail": "Your API key is invalid or expired, please check your API key at https://platform.respan.ai/platform/api/api-keys"
}
```

### 404 Not Found

```json
{
  "detail": "Evaluator not found"
}
```

### 422 Unprocessable Entity

```json
{
  "inputs": {
    "input": ["This field is required."]
  }
}
```

### 500 Internal Server Error

```json
{
  "detail": "Evaluation failed: LLM service temporarily unavailable",
  "error_code": "EVALUATION_EXECUTION_ERROR",
  "retry_after": 30
}
```

## Testing Best Practices

### 1. Test with Realistic Data

Use actual examples from your use case:

```python Python
# Good: Realistic test data
test_data = {
    "inputs": {
        "input": "Actual user question from your application",
        "output": "Actual LLM response you want to evaluate",
        "metadata": {
            "user_context": "Real context from your app"
        }
    }
}
```

### 2. Test Edge Cases

```python Python
# Test with empty responses
edge_case_data = {
    "inputs": {
        "input": "What is AI?",
        "output": "",  # Empty response
        "metadata": {"test_case": "empty_response"}
    }
}

# Test with very long responses
long_response_data = {
    "inputs": {
        "input": "Explain machine learning",
        "output": "Very long response..." * 100,
        "metadata": {"test_case": "long_response"}
    }
}
```

### 3. Validate Configuration

Test your evaluator configuration before production use:

```python Python
# Test multiple examples to validate scoring consistency
test_cases = [
    {"input": "Good question", "output": "Excellent answer", "expected_range": (4, 5)},
    {"input": "Basic question", "output": "Basic answer", "expected_range": (2, 4)},
    {"input": "Complex question", "output": "Poor answer", "expected_range": (1, 2)}
]

for i, case in enumerate(test_cases):
    response = requests.post(url, headers=headers, json={
        "inputs": {
            "input": case["input"],
            "output": case["output"]
        }
    })
    score = response.json()["score"]
    expected_min, expected_max = case["expected_range"]
    
    if expected_min <= score <= expected_max:
        print(f"Test case {i+1}: PASS (score: {score})")
    else:
        print(f"Test case {i+1}: FAIL (score: {score}, expected: {expected_min}-{expected_max})")
```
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
    evaluator_id: "evaluator_id",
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

## Datasets
<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">retrieveDataset</a>({ ...params }) -> Respan.RetrieveDatasetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

## Authentication

- API key: `Authorization: Bearer `

Response (200 OK):

```json
{
  "id": "6d0b2c7e-3a6a-4c09-9c7e-1f2d9e2d3f0a",
  "name": "Support Conversations - July",
  "type": "sampling",
  "description": "Sampled support chats for July",
  "created_at": "2025-07-26T00:00:00Z",
  "updated_at": "2025-07-27T08:10:00Z",
  "organization": 123,
  "initial_log_filters": { "status_code": { "operator": "eq", "value": 200 } },
  "unique_organization_ids": [],
  "timestamps": [],
  "log_count": 250,
  "evaluator": null,
  "status": "ready",
  "running_status": "pending",
  "running_progress": 0,
  "running_at": null,
  "completed_annotation_count": 0
}
```

Errors:

- 401 Unauthorized — Missing/invalid authentication
- 404 Not Found — Dataset not found or not in your organization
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

## Authentication

- API key: `Authorization: Bearer `

Response (204 No Content)

Errors:

- 401 Unauthorized — Missing/invalid authentication
- 404 Not Found — Dataset not found or not in your organization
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

## Authentication

- API key: `Authorization: Bearer `

Request body example:

```json
{
  "name": "Support Conversations - July (v2)",
  "description": "Renamed"
}
```

Response (200 OK):

```json
{
  "id": "6d0b2c7e-3a6a-4c09-9c7e-1f2d9e2d3f0a",
  "name": "Support Conversations - July (v2)",
  "type": "sampling",
  "description": "Renamed",
  "created_at": "2025-07-26T00:00:00Z",
  "updated_at": "2025-07-27T08:10:00Z",
  "organization": 123,
  "initial_log_filters": { "status_code": { "operator": "eq", "value": 200 } },
  "unique_organization_ids": [],
  "timestamps": [],
  "log_count": 250,
  "evaluator": null,
  "status": "ready",
  "running_status": "pending",
  "running_progress": 0,
  "running_at": null,
  "completed_annotation_count": 0
}
```

Errors:

- 400 Bad Request — Invalid payload
- 401 Unauthorized — Missing/invalid authentication
- 404 Not Found — Dataset not found or not in your organization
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
    dataset_id: "dataset_id",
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

Creates a new dataset, either populated with existing spans or empty for manual population. You can specify filters and sampling rate to select which spans to include, or create an empty dataset to add spans manually later.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

## Parameters


- `name` *string* **required**: The name of the dataset.


- `description` *string*: A description of the dataset.


- `sampling` *integer*: Percentage of spans to include (0-100).


- `start_time` *string*: ISO 8601 timestamp for span filtering. Required when `is_empty` is false or not provided. Ignored when `is_empty` is true.


- `end_time` *string*: ISO 8601 timestamp for span filtering. Required when `is_empty` is false or not provided. Ignored when `is_empty` is true.


- `is_empty` *boolean*: Create empty dataset. When `true`, `start_time` and `end_time` are ignored.


- `initial_log_filters` *object*: Filters to apply to select spans for the dataset.
  
**Example**

```json
    {
      "id": {
        "operator": "in",
        "value": ["log_id_1", "log_id_2"]
      }
    }
    ```


## Request Examples


```python Python - Populated Dataset


url = "https://api.respan.ai/api/datasets/"

payload = json.dumps({
  "name": "Support Conversations - July",
  "description": "Sampled support chats for July",
  "sampling": 40,
  "start_time": "2025-07-01T00:00:00Z",
  "end_time": "2025-07-31T23:59:59Z",
  "initial_log_filters": {
    "status_code": {
      "operator": "eq",
      "value": 200
    }
  }
})
headers = {
  'Authorization': 'Bearer YOUR_API_KEY',
  'Content-Type': 'application/json'
}

response = requests.request("POST", url, headers=headers, data=payload)

print(response.text)
```

```python Python - Empty Dataset


url = "https://api.respan.ai/api/datasets/"

payload = json.dumps({
  "name": "Custom Workflow Logs",
  "description": "Manually curated logs for workflow analysis",
  "is_empty": true
})
headers = {
  'Authorization': 'Bearer YOUR_API_KEY',
  'Content-Type': 'application/json'
}

response = requests.request("POST", url, headers=headers, data=payload)

print(response.text)
```


## Response


```json 201 Created - Populated Dataset
{
  "id": "6d0b2c7e-3a6a-4c09-9c7e-1f2d9e2d3f0a",
  "name": "Support Conversations - July",
  "description": "Sampled support chats for July",
  "type": "sampling",
  "status": "ready",
  "log_count": 250,
  "created_at": "2025-07-26T00:00:00Z"
}
```

```json 201 Created - Empty Dataset
{
  "id": "6d0b2c7e-3a6a-4c09-9c7e-1f2d9e2d3f0a",
  "name": "Custom Workflow Logs",
  "description": "Manually curated logs for workflow analysis",
  "type": "sampling",
  "status": "ready",
  "log_count": 0,
  "created_at": "2025-12-09T10:00:00Z"
}
```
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
    name: "name"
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

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">listDatasets</a>() -> Respan.ListDatasetsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

## Authentication

- API key: `Authorization: Bearer `

Response (200 OK):

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "6d0b2c7e-3a6a-4c09-9c7e-1f2d9e2d3f0a",
      "organization_id": 123,
      "updated_by": {
        "first_name": "Ann",
        "last_name": "Lee",
        "email": "ann@example.com"
      },
      "log_count": 250,
      "name": "Support Conversations - July",
      "log_ids": ["..."],
      "description": "Sampled support chats for July",
      "type": "sampling",
      "status": "ready",
      "created_at": "2025-07-26T00:00:00Z",
      "updated_at": "2025-07-27T08:10:00Z",
      "completed_annotation_count": 0,
      "running_status": "pending",
      "running_progress": 0
    }
  ]
}
```

Errors:

- 401 Unauthorized — Missing/invalid authentication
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
await client.datasets.listDatasets();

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

**requestOptions:** `DatasetsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">listspans</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint retrieves the spans that have been added to a dataset. It supports pagination, filtering, and ordering.

## Authentication

- API key: `Authorization: Bearer `

Query Parameters:

- page (integer, optional): Page number for pagination (default: 1)
- page_size (integer, optional): Number of results per page (default: varies based on pagination settings)
- sort_by (string, optional): Field to order results by (default: unique_id). Use a leading minus for descending (e.g. `-timestamp`).
- retrieval_mode (string, optional): Set to `"async"` for background full-object loading when listing many spans.

Request example:

```bash
GET /api/datasets/{dataset_id}/logs/list/?page=1&page_size=10&sort_by=-timestamp
```

Response (200 OK):

```json
{
  "count": 250,
  "next": "https://api.respan.ai/api/datasets/{dataset_id}/logs/list/?page=2&page_size=10&sort_by=-timestamp",
  "previous": null,
  "results": [
    {
      "id": "abc123...",
      "organization_id": "8264a3f4-40c7-476a-97d1-96908127ea21",
      "environment": "prod",
      "timestamp": "2025-10-06T02:40:29.250313Z",
      "start_time": "2025-10-06T02:40:29.250313Z",
      "prompt_tokens": 2020,
      "completion_tokens": 25,
      "total_request_tokens": 2045,
      "cost": 0.0010475,
      "model": "gpt-3.5-turbo",
      "latency": 0.516,
      "status_code": 200,
      "status": "success",
      "prompt": "Hi, this is Taylor calling from HONK...",
      "completion": "Alright, so that's about 120 minutes...",
      "dataset_id": "6dee217e-18c6-468e-ab6d-7b97e2115752",
      "annotation_status": "completed",
      "annotation_completed_by": {
        "first_name": "",
        "last_name": "",
        "email": ""
      },
      "scores": [...]
    }
  ],
  "filters_data": {
    "status_code": {...},
    "model": {...},
    ...
  }
}
```

<Note>
The same URL supports **POST** with a JSON body for complex filtering (e.g. `filters`, `page`, `page_size`). See [List spans with filters](/api-reference/evals/datasets/list-spans-with-filters) for the POST contract.
</Note>

Response Fields:

- count (integer): Total number of spans in the dataset matching the filters
- next (string|null): URL for the next page of results
- previous (string|null): URL for the previous page of results
- results (array): Array of span objects with their details
- filters_data (object): Available filter options for the dataset spans (for building filter UIs)
- Each span includes:
  - Basic span metadata (id, timestamp, tokens, cost, latency, etc.)
  - Model information
  - Prompt and completion text (if available)
  - dataset_id: The dataset this span belongs to
  - annotation_status: Status of human annotation (pending, completed, etc.)
  - annotation_completed_by: User who completed the annotation
  - scores: Array of evaluation scores for this span

Errors:

- 401 Unauthorized — Missing/invalid authentication
- 404 Not Found — Dataset not found or not in your organization

Notes:

- Spans are returned with enriched data including annotation status and evaluation scores
- The endpoint supports the same filter structure as other span listing endpoints
- Results are paginated automatically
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
await client.datasets.listspans({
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

**request:** `Respan.DatasetsListSpansRequest` 
    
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

## Authentication

- API key: `Authorization: Bearer `

<Note>
For complete filter operators and examples, see the [Filters API Reference](/api-reference/reference/filters-api-reference).
</Note>

Request body:

```json
{
  "filters": {
    "model": "gpt-4",
    "metadata.user_id": "user123",
    "created_at": {
      "gte": "2024-01-01T00:00:00Z",
      "lte": "2024-01-31T23:59:59Z"
    }
  },
  "page": 1,
  "page_size": 50
}
```

Request example:

```bash
curl -X POST "https://api.respan.ai/api/datasets/{dataset_id}/logs/list/" \
  -H "Authorization: Bearer " \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "model": "gpt-4",
      "metadata.user_id": "user123",
      "created_at": {
        "gte": "2024-01-01T00:00:00Z",
        "lte": "2024-01-31T23:59:59Z"
      }
    },
    "page": 1,
    "page_size": 50
  }'
```

Response (200 OK):

The response uses the same paginated shape as the GET endpoint: `count`, `next`, `previous`, `results`, and `filters_data`.

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "unique_id": "log_12345",
      "dataset_id": "dataset_67890",
      "input": "...",
      "output": "...",
      "metadata": { "user_id": "user123", "session_id": "session456" },
      "model": "gpt-4",
      "timestamp": "2024-01-15T10:30:00Z",
      "annotation_status": "pending",
      "scores": []
    }
  ],
  "filters_data": {
    "model": {...},
    "status_code": {...}
  }
}
```

Response Fields:

- `count` (integer): Total number of spans matching the filters
- `next` (string|null): URL for the next page of results
- `previous` (string|null): URL for the previous page of results
- `results` (array): Array of span objects matching the filters
- `filters_data` (object): Available filter options for building filter UIs

Errors:

- 401 Unauthorized — Missing/invalid authentication
- 404 Not Found — Dataset not found or not in your organization

Notes:

- Supports complex filtering with nested metadata fields
- Date filters support `gte` (greater than or equal) and `lte` (less than or equal)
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
    dataset_id: "dataset_id",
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

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">createDatasetSpan</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create an individual dataset log from unified format data. Datasets record end-to-end input/output of workflows, so both input and output can be arbitrary JSON structures.

## Authentication

- API key: `Authorization: Bearer `

## Parameters


- `input` *any* **required**: The input data - can be any JSON structure (objects, arrays, strings, etc.)


- `output` *any* **required**: The output data - can be any JSON structure (objects, arrays, strings, etc.)


- `metadata` *object*: Additional metadata fields (model, log_type, custom_identifier, etc.)


- `metrics` *object*: Metric fields (prompt_tokens, completion_tokens, cost, latency, etc.)


Note: Fields can be provided either at top-level or within metadata/metrics objects. This endpoint supports any workflow type - customer support, data processing, API transformations, calculations, etc.

## Request Example


```json Request
{
  "input": {
    "customer_id": "cust_12345",
    "query_type": "billing",
    "message": "I need help with my subscription",
    "priority": "high",
    "user_context": {
      "plan": "premium",
      "account_age_days": 365
    }
  },
  "output": {
    "response": "I'd be happy to help with your subscription. Let me look that up for you.",
    "agent_id": "agent_789",
    "resolution_time_seconds": 120,
    "actions_taken": ["account_lookup", "plan_verification"],
    "satisfaction_score": 4.5,
    "follow_up_required": true
  },
  "metadata": {
    "model": "gpt-4",
    "log_type": "chat",
    "session_id": "sess_abc123",
    "custom_identifier": "support-interaction-v2"
  },
  "metrics": {
    "prompt_tokens": 25,
    "completion_tokens": 18,
    "total_tokens": 43,
    "cost": 0.002,
    "latency": 1.8
  }
}
```


## Examples


```python Python


url = "https://api.respan.ai/api/datasets/{dataset_id}/logs/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "input": {
        "customer_id": "cust_12345",
        "query_type": "billing",
        "message": "I need help with my subscription",
        "priority": "high",
        "user_context": {
            "plan": "premium",
            "account_age_days": 365
        }
    },
    "output": {
        "response": "I'd be happy to help with your subscription. Let me look that up for you.",
        "agent_id": "agent_789",
        "resolution_time_seconds": 120,
        "actions_taken": ["account_lookup", "plan_verification"],
        "satisfaction_score": 4.5,
        "follow_up_required": True
    },
    "metadata": {
        "model": "gpt-4",
        "log_type": "chat",
        "session_id": "sess_abc123",
        "custom_identifier": "support-interaction-v2"
    },
    "metrics": {
        "prompt_tokens": 25,
        "completion_tokens": 18,
        "total_tokens": 43,
        "cost": 0.002,
        "latency": 1.8
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/datasets/{dataset_id}/logs/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "input": {
      "customer_id": "cust_12345",
      "query_type": "billing",
      "message": "I need help with my subscription"
    },
    "output": {
      "response": "I'\''d be happy to help with your subscription.",
      "agent_id": "agent_789",
      "satisfaction_score": 4.5
    },
    "metadata": {
      "model": "gpt-4",
      "log_type": "chat"
    },
    "metrics": {
      "prompt_tokens": 25,
      "completion_tokens": 18,
      "cost": 0.002,
      "latency": 1.8
    }
  }'
```


## Response


```json 201 Created
{
  "message": "Dataset log request completed synchronously (debug mode)!",
  "log_data": {
    "unique_id": "2844b4f401854250aec6ee1ffd8f38be",
    "input": "{\"customer_id\": \"cust_12345\", \"query_type\": \"billing\", \"message\": \"I need help with my subscription\"}",
    "output": {
      "response": "I'd be happy to help with your subscription. Let me look that up for you.",
      "agent_id": "agent_789",
      "resolution_time_seconds": 120,
      "satisfaction_score": 4.5
    },
    "model": "gpt-4",
    "log_type": "chat",
    "prompt_tokens": 25,
    "completion_tokens": 18,
    "cost": 0.002,
    "latency": 1.8,
    "dataset_id": "6828c7e1-51fa-4b05-89be-382567fc2703",
    "status": "success",
    "session_id": "sess_abc123",
    "custom_identifier": "support-interaction-v2"
  }
}
```


## Errors

- 400 Bad Request — Invalid unified format data
- 401 Unauthorized — Missing/invalid authentication
- 404 Not Found — Dataset not found or not in your organization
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
    dataset_id: "dataset_id",
    input: "input",
    output: "output"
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

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">retrievespan</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint retrieves the complete object for a single log within a dataset, including all prompt/completion text and metadata.

## Authentication

- JWT: `Authorization: Bearer `

Request example:

```bash
GET /api/datasets/{dataset_id}/logs/{log_id}/
```

Response (200 OK):

```json
{
  "id": "888d342383e844e185e9cd80b63e4eb1",
  "organization_id": "8264a3f4-40c7-476a-97d1-96908127ea21",
  "organization_key_id": "h5vo0ju3.sha512$$...",
  "environment": "prod",
  "timestamp": "2025-10-06T02:17:58.639822Z",
  "start_time": "2025-10-06T02:17:58.639822Z",
  "prompt_id": "",
  "prompt_name": "",
  "trace_unique_id": "",
  "customer_identifier": "test_customer_identifier",
  "thread_identifier": "thread_id_num_1",
  "custom_identifier": "",
  "unique_organization_id": "8264a3f4-40c7-476a-97d1-96908127ea21",
  "log_type": "text",
  "prompt_tokens": 415,
  "completion_tokens": 12,
  "total_request_tokens": 427,
  "cost": 0.0002285,
  "model": "gpt-3.5-turbo",
  "latency": 0.451,
  "tokens_per_second": 26.60753880266075,
  "time_to_first_token": 0.29,
  "routing_time": 0.0,
  "status_code": 200,
  "status": "success",
  "blurred": false,
  "metadata": {
    "call_id": "thread_id_num_1",
    "agent_id": "agent_5b91562cab41dd0038499773c6",
    "provider": "azure_openai",
    "use_case": "response"
  },
  "system": "## Identity\nYou are Jordan, a helpful dispatcher...",
  "prompt": "Full prompt text here...",
  "completion": "Full completion text here...",
  "messages": [...],
  "dataset_id": "6dee217e-18c6-468e-ab6d-7b97e2115752"
}
```

Errors:

- 401 Unauthorized — Missing/invalid authentication
- 404 Not Found — Log not found in the dataset or dataset not found

Notes:

- This endpoint returns the complete log object, including full prompt and completion text
- The endpoint uses JWT authentication (not API key)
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

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">updateSpan</a>({ ...params }) -> Respan.UpdateSpanResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

## Authentication

- API key: `Authorization: Bearer `

Request body:

```json
{
  "messages": [
    {
      "role": "user",
      "content": "What is the capital of France?"
    },
    {
      "role": "assistant", 
      "content": "The capital of France is Paris."
    }
  ],
  "model": "gpt-4",
  "parameters": {
    "temperature": 0.7,
    "max_tokens": 150
  },
  "metadata": {
    "user_id": "user123",
    "session_id": "session456"
  }
}
```

Request example:

```bash
curl -X PUT "https://api.respan.ai/api/datasets/{dataset_id}/logs/{log_id}/" \
  -H "Authorization: Bearer " \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {
        "role": "user",
        "content": "What is the capital of France?"
      },
      {
        "role": "assistant",
        "content": "The capital of France is Paris."
      }
    ],
    "model": "gpt-4",
    "parameters": {
      "temperature": 0.7,
      "max_tokens": 150
    },
    "metadata": {
      "user_id": "user123",
      "session_id": "session456"
    }
  }'
```

Response (200 OK):

```json
{
  "id": "log_12345",
  "dataset_id": "dataset_67890",
  "messages": [
    {
      "role": "user",
      "content": "What is the capital of France?"
    },
    {
      "role": "assistant",
      "content": "The capital of France is Paris."
    }
  ],
  "model": "gpt-4",
  "parameters": {
    "temperature": 0.7,
    "max_tokens": 150
  },
  "metadata": {
    "user_id": "user123",
    "session_id": "session456"
  },
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T11:45:00Z"
}
```

Errors:

- 401 Unauthorized — Missing/invalid authentication
- 404 Not Found — Dataset or log not found
- 400 Bad Request — Invalid request body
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
await client.datasets.updateSpan({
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

**request:** `Respan.UpdateSpanRequest` 
    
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

## Authentication

- API key: `Authorization: Bearer `

Request example:

```bash
curl -X DELETE "https://api.respan.ai/api/datasets/{dataset_id}/logs/{log_id}/" \
  -H "Authorization: Bearer "
```

Response (204 No Content)

Errors:

- 401 Unauthorized — Missing/invalid authentication
- 404 Not Found — Dataset or log not found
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

## Authentication

- API key: `Authorization: Bearer `

Request body:

```json
{
  "metadata": {
    "user_id": "user456",
    "rating": 5
  }
}
```

Request example:

```bash
curl -X PATCH "https://api.respan.ai/api/datasets/{dataset_id}/logs/{log_id}/" \
  -H "Authorization: Bearer " \
  -H "Content-Type: application/json" \
  -d '{
    "metadata": {
      "user_id": "user456",
      "rating": 5
    }
  }'
```

Response (200 OK):

```json
{
  "id": "log_12345",
  "dataset_id": "dataset_67890",
  "messages": [
    {
      "role": "user",
      "content": "What is the capital of France?"
    },
    {
      "role": "assistant",
      "content": "The capital of France is Paris."
    }
  ],
  "model": "gpt-4",
  "parameters": {
    "temperature": 0.7,
    "max_tokens": 150
  },
  "metadata": {
    "user_id": "user456",
    "session_id": "session456",
    "rating": 5
  },
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T11:45:00Z"
}
```

Errors:

- 401 Unauthorized — Missing/invalid authentication
- 404 Not Found — Dataset or log not found
- 400 Bad Request — Invalid request body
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

## Authentication

- API key: `Authorization: Bearer `

Request body:

- is_deleting_all_logs (boolean, required if no filters; default false)
- filters (object, required unless `is_deleting_all_logs` is true)

Request (filters) example:

```json
{
  "filters": { "status_code": { "operator": "eq", "value": 500 } }
}
```

Request (delete all) example:

```json
{ "is_deleting_all_logs": true }
```

Response (200 OK):

```json
{ "message": "Logs are being removed from dataset in the background" }
```

Errors:

- 400 Bad Request — neither `is_deleting_all_logs` nor `filters` provided
- 404 Not Found — dataset not found or not in your organization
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

Add existing spans from your span history to a dataset based on filter criteria.

**Note:** This endpoint also supports the legacy endpoint `POST /evaluations/datasets/{dataset_id}/logs/` for backward compatibility.

## Authentication

- API key: `Authorization: Bearer `

Request body:

- start_time (string, required, ISO 8601)
- end_time (string, required, ISO 8601)
- filters (object, optional; key name is `filters`)
- sampling_percentage (integer, optional, default 100)

Request example:

```json
{
  "start_time": "2025-07-01T00:00:00Z",
  "end_time": "2025-07-31T23:59:59Z",
  "filters": { "status_code": { "operator": "eq", "value": 200 } },
  "sampling_percentage": 40
}
```

Response (200 OK):

```json
{ "message": "Logs are being added to dataset in the background" }
```

Errors:

- 400 Bad Request — invalid/missing `start_time`/`end_time`, or exceeds plan limit
- 404 Not Found — dataset not found or not in your organization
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
    dataset_id: "dataset_id",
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

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">runEvalOnDataset</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Run evaluators on all spans in a dataset to generate evaluation reports.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `dataset_id` *string* **required**: The ID of the dataset to run evaluations on.


## Request Body


```json Request
{
  "evaluator_slugs": ["char_count_eval", "quality_eval"]
}
```


## Examples


```python Python


dataset_id = "6d0b2c7e-3a6a-4c09-9c7e-1f2d9e2d3f0a"
url = f"https://api.respan.ai/api/datasets/{dataset_id}/eval-reports/create"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "evaluator_slugs": ["char_count_eval", "quality_eval"]
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/datasets/{dataset_id}/eval-reports/create" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "evaluator_slugs": ["char_count_eval", "quality_eval"]
  }'
```


## Response


```json 200 OK
{
  "id": "report_id_123",
  "dataset_id": "6d0b2c7e-3a6a-4c09-9c7e-1f2d9e2d3f0a",
  "status": "running",
  "evaluator_slugs": ["char_count_eval", "quality_eval"]
}
```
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
    dataset_id: "dataset_id",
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

<details><summary><code>client.datasets.<a href="/src/api/resources/datasets/client/Client.ts">listEvalRuns</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all evaluation reports (eval runs) for a specific dataset.

## Authentication

- API key: `Authorization: Bearer `

## Path Parameters


- `dataset_id` *string* **required**: The ID of the dataset to list evaluation reports for.


## Examples


```python Python


dataset_id = "6d0b2c7e-3a6a-4c09-9c7e-1f2d9e2d3f0a"
url = f"https://api.respan.ai/api/datasets/{dataset_id}/eval-reports/list/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/datasets/{dataset_id}/eval-reports/list/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response


```json 200 OK
{
  "count": 2,
  "results": [
    {
      "id": "report_id_123",
      "dataset_id": "6d0b2c7e-3a6a-4c09-9c7e-1f2d9e2d3f0a",
      "status": "completed",
      "evaluator_slugs": ["char_count_eval"],
      "created_at": "2025-07-26T00:00:00Z"
    }
  ]
}
```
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
<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">listScores</a>() -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a list of all evaluation scores.


```Python Python


url = "https://api.respan.ai/api/scores/"
api_key = "YOUR_KEY" # Replace with your actual Respan API key
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```


```json 200 OK
{
  "count": 3,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "eval_result_unique_id_1",
      "created_at": "2024-01-15T10:30:00Z",
      "type": "llm",
      "environment": "test",
      "numerical_value": 4.5,
      "string_value": "Good quality",
      "boolean_value": true,
      "is_passed": false,
      "cost": 0.0,
      "evaluator_id": null,
      "evaluator_slug": "quality_evaluator",
      "log_id": "log_unique_id_1",
      "dataset_id": null
    },
    {
      "id": "eval_result_unique_id_2",
      "created_at": "2024-01-15T11:15:00Z",
      "type": "llm",
      "environment": "production",
      "numerical_value": 3.8,
      "string_value": "Average quality",
      "boolean_value": false,
      "is_passed": true,
      "cost": 0.0,
      "evaluator_id": null,
      "evaluator_slug": "relevance_evaluator",
      "log_id": "log_unique_id_2",
      "dataset_id": null
    }
  ]
}
```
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
await client.scores.listScores();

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

**requestOptions:** `ScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">createScore</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new evaluation score.


- `evaluator_id` *string*: UUID of evaluator created in Respan platform


- `evaluator_slug` *string*: Custom string identifier for your evaluator


- `numerical_value` *number*: Optional numerical score value


- `string_value` *string*: Optional string score value


- `boolean_value` *boolean*: Optional boolean score value


```Python Python


url = "https://api.respan.ai/api/scores/"
api_key = "YOUR_KEY" # Replace with your actual Respan API key
data = {
    "evaluator_slug": "my_custom_evaluator",
    "numerical_value": 4.5,
    "string_value": "Good response quality",
    "boolean_value": True
}
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```json Request
{
  "evaluator_slug": "my_custom_evaluator",
  "numerical_value": 4.5,
  "string_value": "Good response quality",
  "boolean_value": true
}
```


```json 201 Created
{
  "id": "eval_result_unique_id",
  "created_at": "2024-01-15T10:30:00Z",
  "type": "llm",
  "environment": "test",
  "numerical_value": 4.5,
  "string_value": "Good response quality",
  "boolean_value": true,
  "is_passed": false,
  "cost": 0.0,
  "evaluator_id": null,
  "evaluator_slug": "my_custom_evaluator",
  "log_id": null,
  "dataset_id": null
}
```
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
await client.scores.createScore();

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

<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">retrieveScore</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a specific evaluation score by ID.


```Python Python


url = "https://api.respan.ai/api/scores/{id}/"
api_key = "YOUR_KEY" # Replace with your actual Respan API key
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```


```json 200 OK
{
  "id": "eval_result_unique_id",
  "created_at": "2024-01-15T10:30:00Z",
  "type": "llm",
  "environment": "test",
  "numerical_value": 4.5,
  "string_value": "Good quality",
  "boolean_value": true,
  "is_passed": false,
  "cost": 0.0,
  "evaluator_id": null,
  "evaluator_slug": "quality_evaluator",
  "log_id": "log_unique_id",
  "dataset_id": null
}
```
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

Deletes an evaluation score.


```Python Python


url = "https://api.respan.ai/api/scores/{id}/"
api_key = "YOUR_KEY" # Replace with your actual Respan API key
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.delete(url, headers=headers)
print(response.status_code)  # Should print 204 for successful deletion
```


```json 204 No Content
// No response body is returned for successful deletions.
```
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

<details><summary><code>client.scores.<a href="/src/api/resources/scores/client/Client.ts">updateScore</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing evaluation score.


- `numerical_value` *number*: Optional updated numerical score value


- `string_value` *string*: Optional updated string score value


- `boolean_value` *boolean*: Optional updated boolean score value


```Python Python


url = "https://api.respan.ai/api/scores/{id}/"
api_key = "YOUR_KEY" # Replace with your actual Respan API key
data = {
    "numerical_value": 4.8,
    "string_value": "Excellent quality"
}
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```json Request
{
  "numerical_value": 4.8,
  "string_value": "Excellent quality"
}
```


```json 200 OK
{
  "id": "eval_result_unique_id",
  "created_at": "2024-01-15T10:30:00Z",
  "type": "llm",
  "environment": "test",
  "numerical_value": 4.8,
  "string_value": "Excellent quality",
  "boolean_value": true,
  "is_passed": false,
  "cost": 0.0,
  "evaluator_id": null,
  "evaluator_slug": "quality_evaluator",
  "log_id": "log_unique_id",
  "dataset_id": null
}
```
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

## Log Scores
<details><summary><code>client.logScores.<a href="/src/api/resources/logScores/client/Client.ts">listSpanScores</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves all scores associated with a specific log.


```Python Python


url = "https://api.respan.ai/api/logs/{log_id}/scores/"
api_key = "YOUR_KEY" # Replace with your actual Respan API key
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```


```json 200 OK
{
  "count": 2,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "eval_result_unique_id_1",
      "created_at": "2024-01-15T10:30:00Z",
      "type": "llm",
      "environment": "test",
      "numerical_value": 4.5,
      "string_value": "Good quality",
      "boolean_value": true,
      "categorical_value": ["excellent"],
      "is_passed": false,
      "cost": 0.0,
      "evaluator_id": null,
      "evaluator_slug": "quality_evaluator",
      "log_id": "log_unique_id",
      "dataset_id": null
    }
  ]
}
```


## Score Enrichment in Spans

When you retrieve span details, scores are automatically included in the response under a `scores` field with enriched information including evaluator names and score values.

## Score Summary Aggregations

Aggregated score summaries (average scores for numerical evaluators, true/false counts for boolean evaluators) are available in:

- **Spans Summary**: [GET/POST /api/request-logs/summary/](/api-reference/observe/logs/get-spans-summary)
- **Experiment Spans Summary**: GET/POST /evaluations/experiments/{experiment_id}/logs/summary/
- **Dataset Spans Summary**: GET/POST /api/datasets/{dataset_id}/logs/summary/

Score summaries show:
- **Numerical/Percentage evaluators**: Average score (1-5 scale or 0-100%)
- **Boolean evaluators**: True count and false count

See the [Spans Summary endpoint](/api-reference/observe/logs/get-spans-summary) for complete details on the score summary format.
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
await client.logScores.listSpanScores({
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

**requestOptions:** `LogScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.logScores.<a href="/src/api/resources/logScores/client/Client.ts">logScoresCreateSpanScore</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new evaluation score for a specific log. This ensures that only one score exists per evaluator per log.


- `evaluator_id` *string*: UUID of evaluator created in Respan. Either this or `evaluator_slug` must be provided.


- `evaluator_slug` *string*: Custom string identifier for your evaluator. Either this or `evaluator_id` must be provided.


- `numerical_value` *number*: Optional numerical score value.


- `string_value` *string*: Optional string score value.


- `boolean_value` *boolean*: Optional boolean score value.


- `categorical_value` *array*: Optional categorical score value (array of strings). Use when evaluator's `score_value_type` is `categorical`.


```Python Python


url = "https://api.respan.ai/api/logs/{log_id}/scores/"
api_key = "YOUR_KEY" # Replace with your actual Respan API key
data = {
    "evaluator_slug": "my_custom_evaluator",
    "numerical_value": 4.5,
    "string_value": "Good response quality",
    "boolean_value": True
}
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```json Request
{
  "evaluator_slug": "my_custom_evaluator",
  "numerical_value": 4.5,
  "string_value": "Good response quality",
  "boolean_value": true
}
```


```json 201 Created
{
  "id": "eval_result_unique_id",
  "created_at": "2024-01-15T10:30:00Z",
  "type": "llm",
  "environment": "test",
  "numerical_value": 4.5,
  "string_value": "Good response quality",
  "boolean_value": true,
  "is_passed": false,
  "cost": 0.0,
  "evaluator_id": null,
  "evaluator_slug": "my_custom_evaluator",
  "log_id": null,
  "dataset_id": null
}
```

```json 409 Conflict
{
  "error": "A score already exists for this evaluator in this log."
}
```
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
await client.logScores.logScoresCreateSpanScore({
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

**requestOptions:** `LogScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.logScores.<a href="/src/api/resources/logScores/client/Client.ts">retrieveSpanScore</a>({ ...params }) -> Respan.RetrieveSpanScoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets detailed information about a specific score for a log.


```Python Python


url = "https://api.respan.ai/api/logs/{log_id}/scores/{score_id}/"
api_key = "YOUR_KEY" # Replace with your actual Respan API key
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```


```json 200 OK
{
  "id": "eval_result_unique_id",
  "created_at": "2024-01-15T10:30:00Z",
  "type": "llm",
  "environment": "test",
  "numerical_value": 4.5,
  "string_value": "Good quality",
  "boolean_value": true,
  "categorical_value": ["excellent"],
  "is_passed": false,
  "cost": 0.0,
  "evaluator_id": null,
  "evaluator_slug": "quality_evaluator",
  "log_id": "log_unique_id",
  "dataset_id": null
}
```


## Score Enrichment in Spans

When you retrieve span details, scores are automatically included in the response under a `scores` field. This enriched format includes:

- **evaluator_name**: Human-readable name of the evaluator
- **evaluator_slug**: URL-friendly identifier
- **score_value**: The actual score value (numerical, boolean, etc.)

Example enriched scores in a span response:
```json
{
  "id": "log_abc123",
  "model": "gpt-4",
  "scores": {
    "550e8400-e29b-41d4-a716-446655440000": {
      "evaluator_name": "Response Quality",
      "evaluator_slug": "quality_v1",
      "score_value": 4.5
    }
  }
}
```

## Score Summary Aggregations

Aggregated score summaries are available in summary endpoints. These show average scores for numerical evaluators and true/false counts for boolean evaluators:

- **Spans Summary**: [GET/POST /api/request-logs/summary/](/api-reference/observe/logs/get-spans-summary)
- **Experiment Spans Summary**: GET/POST /evaluations/experiments/{experiment_id}/logs/summary/
- **Dataset Spans Summary**: GET/POST /api/datasets/{dataset_id}/logs/summary/

See the [Spans Summary endpoint](/api-reference/observe/logs/get-spans-summary) for complete details on the score summary format.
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
await client.logScores.retrieveSpanScore({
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

**requestOptions:** `LogScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.logScores.<a href="/src/api/resources/logScores/client/Client.ts">deleteSpanScore</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes a score from a log.


```Python Python


url = "https://api.respan.ai/api/logs/{log_id}/scores/{score_id}/"
api_key = "YOUR_KEY" # Replace with your actual Respan API key
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.delete(url, headers=headers)
print(response.status_code)  # Should print 204 for successful deletion
```


```json 204 No Content
// No response body is returned for successful deletions.
```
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
await client.logScores.deleteSpanScore({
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

**requestOptions:** `LogScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.logScores.<a href="/src/api/resources/logScores/client/Client.ts">updateSpanScore</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing score for a specific log.


- `numerical_value` *number*: Optional updated numerical score value.


- `string_value` *string*: Optional updated string score value.


- `boolean_value` *boolean*: Optional updated boolean score value.


- `categorical_value` *array*: Optional updated categorical score value (array of strings). Use when evaluator's `score_value_type` is `categorical`.


```Python Python


url = "https://api.respan.ai/api/logs/{log_id}/scores/{score_id}/"
api_key = "YOUR_KEY" # Replace with your actual Respan API key
data = {
    "numerical_value": 4.8,
    "string_value": "Excellent quality"
}
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```json Request
{
  "numerical_value": 4.8,
  "string_value": "Excellent quality"
}
```


```json 200 OK
{
  "id": "eval_result_unique_id",
  "created_at": "2024-01-15T10:30:00Z",
  "type": "llm",
  "environment": "test",
  "numerical_value": 4.8,
  "string_value": "Excellent quality",
  "boolean_value": true,
  "is_passed": false,
  "cost": 0.0,
  "evaluator_id": null,
  "evaluator_slug": "quality_evaluator",
  "log_id": "log_unique_id",
  "dataset_id": null
}
```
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
await client.logScores.updateSpanScore({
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

**requestOptions:** `LogScoresClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Models
<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">listModels</a>() -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

- *array*: A list of models.

**Example**

```json
{
    "models": [
       {
        "model_name":"gpt-3.5-turbo",
        "max_context_window":4096,
        "input_cost":0.5,
        "output_cost":0.1,
        "rate_limit":30000,
        "provider": {
            "provider_name": "OpenAI",
            "provider_id": "openai",
            "moderation": "Filtered",
            "credential_fields": [
                "api_key" // The API key for the provider
            ]
        }
       },
       // ... other models ... 
    ]
}
```

## Model parameters


- *string*: The name used in `model` parameter for calling the Respan [chat completion](/api-reference/develop/gateway/create-chat-completion) endpoint.


- *number*: The maximum number of tokens the model can process in one API call.


- *number*: Cost in US dollars for 1 million input tokens.


- *number*: Cost in US dollars for 1 million output tokens.


- *number*: The rate limit for calling this model with Respan.


- *object*: The provider of the model.
    
**Properties**


- *string*: The name of the provider.

        
- *string*: The ID of the provider.

        
- *string*: The moderation level of the provider. Possible values: `Filtered`, `Unfiltered`.

        
- *array*: The fields required to authenticate with the provider.


```json
{
    "models": [
       {
        "model_name":"gpt-3.5-turbo",
        "max_context_window":4096,
        "input_cost":0.5,
        "output_cost":0.1,
        "rate_limit":30000,
        "provider": {
            "provider_name": "OpenAI",
            "provider_id": "openai",
            "moderation": "Filtered",
            "credential_fields": [
                "api_key" // The API key for the provider
            ]
        }
       },
       // ... other models ... 
    ]
}
```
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
await client.models.listModels();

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

**requestOptions:** `ModelsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">listCustomModels</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve all models accessible to your organization, including both global models (shared across all organizations) and your custom models.

## Query parameters


- `sort_by` *string*: Field to sort by.
  
  
**Example**

```
  ?sort_by=model_name
  ```


- `all` *boolean*: If `true`, returns all models without pagination.


## Response

Returns an array of model objects with their configurations and associated providers.

**Model types:**
- **Global models** (`affiliation_category: "respan"`): Shared across all organizations
- **Custom models** (`affiliation_category: "custom"`): Organization-specific models


```json 200 OK
[
  {
    "id": "my-custom-gpt-4",
    "model_name": "my-custom-gpt-4",
    "display_name": "My Custom GPT-4",
    "base_model_name": "gpt-4",
    "affiliation_category": "custom",
    "is_called_by_custom_name": false,
    "input_cost": 0.03,
    "output_cost": 0.06,
    "cache_hit_input_cost": 0.0,
    "cache_creation_input_cost": 0.0,
    "max_context_window": 8192,
    "streaming_support": 1,
    "function_call": 1,
    "image_support": 0,
    "source": "db",
    "provider": {
      "id": "my-custom-provider",
      "provider_id": "my-custom-provider",
      "provider_name": "My Custom Provider",
      "organization_id": 123
    }
  },
  {
    "id": "openai/gpt-4",
    "model_name": "openai/gpt-4",
    "display_name": "GPT-4",
    "affiliation_category": "respan",
    "input_cost": 0.03,
    "output_cost": 0.06,
    "max_context_window": 8192,
    "streaming_support": 1,
    "function_call": 1,
    "image_support": 0,
    "source": "hardcoded",
    "provider": null
  }
]
```

```json 401 Unauthorized
{
  "detail": "Authentication credentials were not provided."
}
```


```python Python


url = "https://api.respan.ai/api/models/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}
params = {"sort_by": "model_name"}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

```typescript TypeScript
const url = 'https://api.respan.ai/api/models/?sort_by=model_name';
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY'
};

const response = await fetch(url, {
    method: 'GET',
    headers: headers
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl "https://api.respan.ai/api/models/?sort_by=model_name" \
  -H "Authorization: Bearer YOUR_API_KEY"
```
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
await client.models.listCustomModels();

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

Create a new custom model or update an existing one (upsert by `model_name`). Custom models allow you to define organization-specific configurations with custom pricing, capabilities, and provider associations.

<Note>
**Upsert behavior**: If a model with the same `model_name` already exists in your organization, it will be updated with the new values.
</Note>

## Request body


- `model_name` *string* **required**: Unique model name within your organization. This will be used to reference the model in API calls.
  
  
**Example**

```json
  "model_name": "my-custom-gpt-4"
  ```


- `base_model_name` *string*: Base model to inherit properties from. Can be a global model (e.g., `"gpt-4"`) or another custom model.
  
  
**Example**

```json
  "base_model_name": "gpt-4"
  ```


- `display_name` *string*: Human-readable display name for the model.
  
  
**Example**

```json
  "display_name": "My Custom GPT-4"
  ```


- `custom_provider_id` *integer | string*: ID or `provider_id` of the custom provider to associate with this model. See [Custom Providers](/api-reference/manage/models/custom-providers/list).
  
  
**Example**

```json
  "custom_provider_id": "my-azure-provider"
  ```


- `provider_id` *integer | string*: Alternative to `custom_provider_id`. Either one can be used.


### Pricing


- `input_cost` *float*: Cost per 1M input tokens in USD.
  
  
**Example**

```json
  "input_cost": 0.025
  ```


- `output_cost` *float*: Cost per 1M output tokens in USD.
  
  
**Example**

```json
  "output_cost": 0.075
  ```


- `cache_hit_input_cost` *float*: Cost per 1M cached input tokens in USD.


- `cache_creation_input_cost` *float*: Cost per 1M cache creation tokens in USD.


### Capabilities


- `max_context_window` *integer*: Maximum context window size for the model.
  
  
**Example**

```json
  "max_context_window": 8192
  ```


- `streaming_support` *integer*: Streaming support. `0` for no, `1` for yes.


- `function_call` *integer*: Function calling support. `0` for no, `1` for yes.


- `image_support` *integer*: Image/vision support. `0` for no, `1` for yes.


- `supported_params_override` *object*: Override UI parameter support for this model in the Playground. See the model detail endpoint for current values.
  
  
**Example**

```json
  {
    "supported_params_override": {
      "temperature": {
        "name": "temperature",
        "type": "number",
        "default": 0.7,
        "min": 0,
        "max": 1.5
      }
    }
  }
  ```


## Response

Returns the created or updated model object.


```json 201 Created
{
  "id": "my-custom-gpt-4",
  "model_name": "my-custom-gpt-4",
  "display_name": "My Custom GPT-4",
  "base_model_name": "gpt-4",
  "affiliation_category": "custom",
  "is_called_by_custom_name": false,
  "input_cost": 0.025,
  "output_cost": 0.075,
  "cache_hit_input_cost": 0.0,
  "cache_creation_input_cost": 0.0,
  "max_context_window": 8192,
  "streaming_support": 1,
  "function_call": 1,
  "image_support": 0,
  "source": "db",
  "provider": {
    "id": "my-custom-provider",
    "provider_id": "my-custom-provider",
    "provider_name": "My Custom Provider",
    "organization_id": 123
  }
}
```

```json 400 Bad Request
{
  "error": "Base model not found"
}
```

```json 401 Unauthorized
{
  "detail": "Authentication credentials were not provided."
}
```


```python Python


url = "https://api.respan.ai/api/models/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}
payload = {
    "model_name": "my-custom-gpt-4",
    "base_model_name": "gpt-4",
    "display_name": "My Custom GPT-4",
    "custom_provider_id": "my-azure-provider",
    "input_cost": 0.025,
    "output_cost": 0.075
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

```typescript TypeScript
const url = 'https://api.respan.ai/api/models/';
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY',
    'Content-Type': 'application/json'
};

const payload = {
    model_name: 'my-custom-gpt-4',
    base_model_name: 'gpt-4',
    display_name: 'My Custom GPT-4',
    custom_provider_id: 'my-azure-provider',
    input_cost: 0.025,
    output_cost: 0.075
};

const response = await fetch(url, {
    method: 'POST',
    headers: headers,
    body: JSON.stringify(payload)
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl -X POST "https://api.respan.ai/api/models/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model_name": "my-custom-gpt-4",
    "base_model_name": "gpt-4",
    "display_name": "My Custom GPT-4",
    "custom_provider_id": "my-azure-provider",
    "input_cost": 0.025,
    "output_cost": 0.075
  }'
```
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

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">retrieveCustomModel</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific model by its model name. Returns detailed configuration including associated provider and supported parameters.

<Note>
**Permissions**: Global models are accessible by anyone. Custom models are only accessible by the owning organization.
</Note>

## Path parameters


- `model_name` *string* **required**: The model's unique name. Can include slashes (e.g., `openai/gpt-4`).
  
  
**Example**

```
  my-custom-gpt-4
  ```


## Response

Returns the model object with full configuration details.


```json 200 OK
{
  "id": "my-custom-gpt-4",
  "model_name": "my-custom-gpt-4",
  "display_name": "My Custom GPT-4",
  "base_model_name": "gpt-4",
  "affiliation_category": "custom",
  "is_called_by_custom_name": false,
  "input_cost": 0.025,
  "output_cost": 0.075,
  "cache_hit_input_cost": 0.0,
  "cache_creation_input_cost": 0.0,
  "max_context_window": 8192,
  "streaming_support": 1,
  "function_call": 1,
  "image_support": 0,
  "source": "db",
  "provider": {
    "id": "my-custom-provider",
    "provider_id": "my-custom-provider",
    "provider_name": "My Custom Provider",
    "organization_id": 123
  }
}
```

```json 404 Not Found
{
  "detail": "Not found."
}
```

```json 403 Forbidden
{
  "detail": "Cannot access objects owned by others"
}
```

```json 401 Unauthorized
{
  "detail": "Authentication credentials were not provided."
}
```


```python Python


model_name = "my-custom-gpt-4"
url = f"https://api.respan.ai/api/models/{model_name}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```typescript TypeScript
const modelName = 'my-custom-gpt-4';
const url = `https://api.respan.ai/api/models/${modelName}/`;
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY'
};

const response = await fetch(url, {
    method: 'GET',
    headers: headers
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl "https://api.respan.ai/api/models/my-custom-gpt-4/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```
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

Delete a specific custom model from your organization.

<Note>
**Important**: This action is permanent and cannot be undone. Only custom models (`source: "db"`) can be deleted. Hardcoded models synced from code cannot be deleted as they will be recreated on the next deployment.
</Note>

## Path parameters


- `model_name` *string* **required**: The model's unique name to delete.
  
  
**Example**

```
  my-custom-gpt-4
  ```


## Response

Returns no content on successful deletion.


```text 204 No Content
```

```json 403 Forbidden
{
  "detail": "Cannot delete hardcoded models. They are synced from code and will be recreated on next deployment. Only database-only models can be deleted."
}
```

```json 404 Not Found
{
  "detail": "Not found."
}
```

```json 401 Unauthorized
{
  "detail": "Authentication credentials were not provided."
}
```


```python Python


model_name = "my-custom-gpt-4"
url = f"https://api.respan.ai/api/models/{model_name}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.delete(url, headers=headers)
print(f"Status code: {response.status_code}")
```

```typescript TypeScript
const modelName = 'my-custom-gpt-4';
const url = `https://api.respan.ai/api/models/${modelName}/`;
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY'
};

const response = await fetch(url, {
    method: 'DELETE',
    headers: headers
});

console.log(`Status code: ${response.status}`);
```

```bash cURL
curl -X DELETE "https://api.respan.ai/api/models/my-custom-gpt-4/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```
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

Update a specific custom model. Only the provided fields will be updated - other fields remain unchanged.

<Note>
**Restrictions**: 
- Only custom models can be updated (not global models)
- The `model_name` field is read-only and cannot be changed
- Only the owning organization can update their custom models
</Note>

## Path parameters


- `model_name` *string* **required**: The model's unique name to update.
  
  
**Example**

```
  my-custom-gpt-4
  ```


## Request body

All fields are optional. Only provide the fields you want to update.


- `display_name` *string*: Human-readable display name for the model.
  
  
**Example**

```json
  "display_name": "My Updated Custom GPT-4"
  ```


- `custom_provider_id` *integer | string*: ID or `provider_id` of the custom provider to associate with this model.


### Pricing


- `input_cost` *float*: Cost per 1M input tokens in USD.
  
  
**Example**

```json
  "input_cost": 0.030
  ```


- `output_cost` *float*: Cost per 1M output tokens in USD.


- `cache_hit_input_cost` *float*: Cost per 1M cached input tokens in USD.


- `cache_creation_input_cost` *float*: Cost per 1M cache creation tokens in USD.


### Capabilities


- `max_context_window` *integer*: Maximum context window size for the model.


- `streaming_support` *integer*: Streaming support. `0` for no, `1` for yes.


- `function_call` *integer*: Function calling support. `0` for no, `1` for yes.


- `image_support` *integer*: Image/vision support. `0` for no, `1` for yes.


- `supported_params_override` *object*: Partial override of UI parameter support. New overrides are merged with existing ones.
  
  
**Example**

```json
  {
    "supported_params_override": {
      "temperature": {
        "name": "temperature",
        "type": "number",
        "default": 0.7,
        "min": 0,
        "max": 1.5
      }
    }
  }
  ```


## Response

Returns the updated model object.


```json 200 OK
{
  "id": "my-custom-gpt-4",
  "model_name": "my-custom-gpt-4",
  "display_name": "My Updated Custom GPT-4",
  "base_model_name": "gpt-4",
  "affiliation_category": "custom",
  "input_cost": 0.030,
  "output_cost": 0.075,
  "max_context_window": 8192,
  "streaming_support": 1,
  "function_call": 1,
  "image_support": 0,
  "source": "db",
  "provider": {
    "id": "my-custom-provider",
    "provider_id": "my-custom-provider",
    "provider_name": "My Custom Provider",
    "organization_id": 123
  }
}
```

```json 403 Forbidden
{
  "detail": "Cannot modify hardcoded models. They are synced from code and will be overwritten on next deployment. Only database-only models can be modified."
}
```

```json 404 Not Found
{
  "detail": "Not found."
}
```

```json 401 Unauthorized
{
  "detail": "Authentication credentials were not provided."
}
```


```python Python


model_name = "my-custom-gpt-4"
url = f"https://api.respan.ai/api/models/{model_name}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}
payload = {
    "display_name": "My Updated Custom GPT-4",
    "input_cost": 0.030
}

response = requests.patch(url, headers=headers, json=payload)
print(response.json())
```

```typescript TypeScript
const modelName = 'my-custom-gpt-4';
const url = `https://api.respan.ai/api/models/${modelName}/`;
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY',
    'Content-Type': 'application/json'
};

const payload = {
    display_name: 'My Updated Custom GPT-4',
    input_cost: 0.030
};

const response = await fetch(url, {
    method: 'PATCH',
    headers: headers,
    body: JSON.stringify(payload)
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/models/my-custom-gpt-4/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "display_name": "My Updated Custom GPT-4",
    "input_cost": 0.030
  }'
```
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

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">listCustomProviders</a>() -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve all custom providers for your organization. Custom providers allow you to configure custom LLM API endpoints with your own credentials and settings.

<Note>
**Sensitive fields**: The `api_key` and `extra_kwargs` fields are write-only and never returned in API responses for security reasons.
</Note>

## Response

Returns an array of custom provider objects.


```json 200 OK
[
  {
    "id": "my-azure-provider",
    "provider_id": "my-azure-provider",
    "provider_name": "My Azure Provider",
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-01-15T10:30:00Z"
  },
  {
    "id": "my-openai-provider",
    "provider_id": "my-openai-provider",
    "provider_name": "My OpenAI Provider",
    "created_at": "2024-01-16T14:20:00Z",
    "updated_at": "2024-01-16T14:20:00Z"
  }
]
```

```json 401 Unauthorized
{
  "detail": "Authentication credentials were not provided."
}
```


```python Python


url = "https://api.respan.ai/api/providers/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```typescript TypeScript
const url = 'https://api.respan.ai/api/providers/';
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY'
};

const response = await fetch(url, {
    method: 'GET',
    headers: headers
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl "https://api.respan.ai/api/providers/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```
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
await client.models.listCustomProviders();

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

Create a new custom provider or update an existing one (upsert by `provider_id`). Custom providers allow you to configure custom LLM API endpoints with your own credentials.

<Note>
**Upsert behavior**: If a provider with the same `provider_id` already exists in your organization, it will be updated with the new values.
</Note>

<Note>
**Write-only fields**: The `api_key` and `extra_kwargs` fields are accepted in requests but never returned in responses for security reasons.
</Note>

## Request body


- `provider_id` *string* **required**: Unique provider identifier within your organization.
  
  
**Example**

```json
  "provider_id": "my-azure-provider"
  ```


- `provider_name` *string* **required**: Human-readable provider name.
  
  
**Example**

```json
  "provider_name": "My Azure Provider"
  ```


- `api_key` *string*: API key for the provider (write-only, never returned in responses).
  
  
**Example**

```json
  "api_key": "your-api-key-here"
  ```


- `extra_kwargs` *object*: Additional provider configuration (write-only, never returned in responses).
  
  
  
**Common fields**

- `base_url` (string): Custom API base URL
  - `timeout` (integer): Request timeout in seconds
  - `temperature` (float): Default temperature setting
  - `max_tokens` (integer): Default max tokens

  
  
**Example**

```json
  {
    "extra_kwargs": {
      "base_url": "https://my-azure-endpoint.openai.azure.com",
      "timeout": 60
    }
  }
  ```


## Response

Returns the created or updated provider object (without sensitive fields).


```json 201 Created
{
  "id": "my-azure-provider",
  "provider_id": "my-azure-provider",
  "provider_name": "My Azure Provider",
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
```

```json 200 OK (Updated)
{
  "id": "my-azure-provider",
  "provider_id": "my-azure-provider",
  "provider_name": "My Azure Provider",
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T12:00:00Z"
}
```

```json 401 Unauthorized
{
  "detail": "Authentication credentials were not provided."
}
```


```python Python


url = "https://api.respan.ai/api/providers/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}
payload = {
    "provider_id": "my-azure-provider",
    "provider_name": "My Azure Provider",
    "api_key": "your-api-key",
    "extra_kwargs": {
        "base_url": "https://my-azure-endpoint.openai.azure.com"
    }
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

```typescript TypeScript
const url = 'https://api.respan.ai/api/providers/';
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY',
    'Content-Type': 'application/json'
};

const payload = {
    provider_id: 'my-azure-provider',
    provider_name: 'My Azure Provider',
    api_key: 'your-api-key',
    extra_kwargs: {
        base_url: 'https://my-azure-endpoint.openai.azure.com'
    }
};

const response = await fetch(url, {
    method: 'POST',
    headers: headers,
    body: JSON.stringify(payload)
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl -X POST "https://api.respan.ai/api/providers/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "provider_id": "my-azure-provider",
    "provider_name": "My Azure Provider",
    "api_key": "your-api-key",
    "extra_kwargs": {
      "base_url": "https://my-azure-endpoint.openai.azure.com"
    }
  }'
```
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
    provider_id: "provider_id",
    provider_name: "provider_name"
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

<details><summary><code>client.models.<a href="/src/api/resources/models/client/Client.ts">retrieveCustomProvider</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a specific custom provider by its primary key ID.

<Note>
**Sensitive fields**: The `api_key` and `extra_kwargs` fields are never returned in API responses for security reasons.
</Note>

## Path parameters


- `provider_id` *integer* **required**: The provider's primary key ID (numeric database ID).
  
  
**Example**

```
  123
  ```


## Response

Returns the provider object without sensitive fields.


```json 200 OK
{
  "id": "my-azure-provider",
  "provider_id": "my-azure-provider",
  "provider_name": "My Azure Provider",
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
```

```json 404 Not Found
{
  "detail": "Not found."
}
```

```json 401 Unauthorized
{
  "detail": "Authentication credentials were not provided."
}
```


```python Python


provider_pk = 123
url = f"https://api.respan.ai/api/providers/{provider_pk}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```typescript TypeScript
const providerPk = 123;
const url = `https://api.respan.ai/api/providers/${providerPk}/`;
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY'
};

const response = await fetch(url, {
    method: 'GET',
    headers: headers
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl "https://api.respan.ai/api/providers/123/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```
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

Delete a specific custom provider from your organization.

<Note>
**Important**: 
- This action is permanent and cannot be undone
- Managed providers (`is_managed: true`) cannot be deleted as they are managed by Respan
- Deleting a provider may affect models that reference it
</Note>

## Path parameters


- `provider_id` *integer* **required**: The provider's primary key ID to delete.
  
  
**Example**

```
  123
  ```


## Response

Returns no content on successful deletion.


```text 204 No Content
```

```json 403 Forbidden
{
  "error": "Cannot delete managed provider. This provider is managed by Respan and cannot be deleted."
}
```

```json 404 Not Found
{
  "detail": "Not found."
}
```

```json 401 Unauthorized
{
  "detail": "Authentication credentials were not provided."
}
```


```python Python


provider_pk = 123
url = f"https://api.respan.ai/api/providers/{provider_pk}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.delete(url, headers=headers)
print(f"Status code: {response.status_code}")
```

```typescript TypeScript
const providerPk = 123;
const url = `https://api.respan.ai/api/providers/${providerPk}/`;
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY'
};

const response = await fetch(url, {
    method: 'DELETE',
    headers: headers
});

console.log(`Status code: ${response.status}`);
```

```bash cURL
curl -X DELETE "https://api.respan.ai/api/providers/123/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```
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

Update a specific custom provider. Only the provided fields will be updated - other fields remain unchanged.

<Note>
**Restrictions**: 
- The `provider_id` field is read-only and cannot be changed
- Only the owning organization can update their custom providers
- Managed providers (`is_managed: true`) cannot have critical fields modified
</Note>

## Path parameters


- `provider_id` *integer* **required**: The provider's primary key ID to update.
  
  
**Example**

```
  123
  ```


## Request body

All fields are optional. Only provide the fields you want to update.


- `provider_name` *string*: Human-readable provider name.
  
  
**Example**

```json
  "provider_name": "Updated Azure Provider"
  ```


- `api_key` *string*: API key for the provider (write-only, never returned in responses).
  
  
**Example**

```json
  "api_key": "new-api-key"
  ```


- `extra_kwargs` *object*: Additional provider configuration (write-only, never returned in responses).
  
  
**Example**

```json
  {
    "extra_kwargs": {
      "base_url": "https://updated-endpoint.openai.azure.com",
      "timeout": 90
    }
  }
  ```


## Response

Returns the updated provider object without sensitive fields.


```json 200 OK
{
  "id": "my-azure-provider",
  "provider_id": "my-azure-provider",
  "provider_name": "Updated Azure Provider",
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T12:00:00Z"
}
```

```json 404 Not Found
{
  "detail": "Not found."
}
```

```json 401 Unauthorized
{
  "detail": "Authentication credentials were not provided."
}
```


```python Python


provider_pk = 123
url = f"https://api.respan.ai/api/providers/{provider_pk}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}
payload = {
    "provider_name": "Updated Azure Provider",
    "api_key": "new-api-key"
}

response = requests.patch(url, headers=headers, json=payload)
print(response.json())
```

```typescript TypeScript
const providerPk = 123;
const url = `https://api.respan.ai/api/providers/${providerPk}/`;
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY',
    'Content-Type': 'application/json'
};

const payload = {
    provider_name: 'Updated Azure Provider',
    api_key: 'new-api-key'
};

const response = await fetch(url, {
    method: 'PATCH',
    headers: headers,
    body: JSON.stringify(payload)
});

const data = await response.json();
console.log(data);
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/providers/123/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "provider_name": "Updated Azure Provider",
    "api_key": "new-api-key"
  }'
```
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
<details><summary><code>client.temporaryApiKeys.<a href="/src/api/resources/temporaryApiKeys/client/Client.ts">listApiKeys</a>() -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

You can list all temporary API keys by sending a GET request to the temporary keys endpoint.

## Response

```json
{
    "results": [
        {
            "id": "vcjRcdm8...",
            "name": "Respan temporary key",
            "expiry_date": "2025-03-15T01:19:33.263343Z",
            "max_usage": -1,
        },
        {
            "id": "vcjRcdm8...",
            "name": "Respan temporary key",
            "expiry_date": "2025-03-15T01:19:33.263343Z",
            "max_usage": -1,
        }
    ],
    "count": 0,
    "previous": null, // pagination
    "next": null, // pagination
    "current_filters": {}
}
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
await client.temporaryApiKeys.listApiKeys();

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

**requestOptions:** `TemporaryApiKeysClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.temporaryApiKeys.<a href="/src/api/resources/temporaryApiKeys/client/Client.ts">createApiKey</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

You can create a temporary API key by sending a POST request to the temporary keys endpoint. Keys will not show in the platform.

## Body


- `name` *string*: The name of the temporary API key.


- `expiry_date` *string*: The expiry date of the temporary API key. 
    
    It should be ISO format string, like `2025-03-15T01:19:33.263343Z`


- `max_usage` *integer*: Number of times this key can be used for logging. -1 being default, means infinite times


- `rate_limit` *integer*: Calls per minute. This is going to be overridden by the plan's rate limit. 

Default is `Null`.


- `spending_limit` *float*: Spending with proxy. In US dollars

Default is `Null`.


- `is_test` *boolean*: Is this a test key or a prod key

Default is `false`.


## Response
<Warning>
This is the only time the `api_key` will show, KEEP IT SOME WHERE SAFE
</Warning>

```json
{
    "id": "vcjRcdm8...",
    "api_key": "vcjRcdm8.5hSZiXrA698O6KAiWX5CJj8Zrbp0H6gV", // This is the only time this will show, KEEP IT SOME WHERE SAFE
    "prefix": "vcjRcdm8",
    "created": "2025-03-16T01:19:17.074170Z",
    "name": "Respan temporary key",
    "revoked": false,
    "expiry_date": "2025-03-15T01:19:33.263343Z",
    "key_usage": 0,
    "max_usage": -1,
    "last_used": "1970-01-01T00:00:00Z",
    "rate_limit": null,
    "spending_limit": null,
    "spending_in_period": 0.0,
    "is_test": false,
    "is_temporary": true
}
```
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
await client.temporaryApiKeys.createApiKey();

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

<details><summary><code>client.temporaryApiKeys.<a href="/src/api/resources/temporaryApiKeys/client/Client.ts">retrieveApiKey</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

You can retrieve a temporary API key by sending a GET request to the temporary keys endpoint.

## Path parameters


- `id` *string*: The ID of the temporary API key to retrieve.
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

You can delete a temporary API key by sending a DELETE request to the temporary keys endpoint.

## Path parameters


- `id` *string*: The ID of the temporary API key to delete.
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

<details><summary><code>client.temporaryApiKeys.<a href="/src/api/resources/temporaryApiKeys/client/Client.ts">updateApiKey</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

You can update a temporary API key by sending a PUT request to the temporary keys endpoint.

## Path parameters


- `id` *string*: The ID of the temporary API key to update.


## Body


- `name` *string*: The name of the temporary API key.


- `expiry_date` *string*: The expiry date of the temporary API key.


- `is_test` *boolean*: Is this a test key or a prod key


- `prefix` *string*: The prefix of the temporary API key.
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
<details><summary><code>client.creditTransactions.<a href="/src/api/resources/creditTransactions/client/Client.ts">creditTransactionsList</a>({ ...params }) -> core.Page&lt;Record&lt;string, unknown&gt;, Respan.CreditTransactionsListResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all credit transactions for your organization with complete audit trail history. Transactions are append-only and immutable, providing a permanent record of all credit changes.

<Note>
Credits only apply to the Chat Completions endpoint (`/api/chat/completions`). All other endpoints require customer-provided API credentials.
</Note>

## Query parameters


- `page` *integer*: Page number for pagination.


- `page_size` *integer*: Number of items per page. Maximum is 1000.


## Response fields

### Transaction object


  Unique transaction identifier (e.g., `ct_1a2b3c4d5e6f7g8h`)


  Subscription ID for the organization


  Organization's unique identifier (UUID format)


  Transaction amount in USD
  - Positive: Adds credits (purchase, grant, bonus)
  - Negative: Removes credits (adjustment, refund)


  Type of transaction:
  - `purchase` - Customer purchased credits
  - `grant` - Admin granted free credits
  - `adjustment` - Admin adjustment (positive or negative)
  - `refund` - Refund issued
  - `bonus` - Promotional or bonus credits


  When transaction was created (ISO 8601 format)


  Expiration date for time-limited credits (nullable)


  Human-readable description of the transaction


  Stripe payment intent ID (for purchases)


  Additional JSON metadata


## Response


```json 200 OK
{
  "count": 3,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "ct_3c4d5e6f",
      "organization_subscription": 42,
      "unique_organization_id": "8264a3f4-40c7-476a-97d1-96908127ea21",
      "amount": -50.0,
      "transaction_type": "adjustment",
      "created_at": "2025-12-27T11:00:00.000Z",
      "expires_at": null,
      "description": "Correcting previous grant error",
      "stripe_payment_intent_id": "",
      "metadata": {}
    },
    {
      "id": "ct_2b3c4d5e",
      "organization_subscription": 42,
      "unique_organization_id": "8264a3f4-40c7-476a-97d1-96908127ea21",
      "amount": 100.0,
      "transaction_type": "grant",
      "created_at": "2025-12-27T10:30:00.000Z",
      "expires_at": null,
      "description": "Welcome bonus",
      "stripe_payment_intent_id": "",
      "metadata": {}
    },
    {
      "id": "ct_1a2b3c4d",
      "organization_subscription": 42,
      "unique_organization_id": "8264a3f4-40c7-476a-97d1-96908127ea21",
      "amount": 500.0,
      "transaction_type": "purchase",
      "created_at": "2025-12-27T09:00:00.000Z",
      "expires_at": null,
      "description": "Credit purchase",
      "stripe_payment_intent_id": "pi_1234567890abcdef",
      "metadata": {}
    }
  ]
}
```

```json 401 Unauthorized
{
  "detail": "Your API key is invalid or expired"
}
```


```python Python


url = "https://api.respan.ai/api/credit-transactions/list/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```typescript TypeScript
const url = 'https://api.respan.ai/api/credit-transactions/list/';
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY'
};

const response = await fetch(url, {
    method: 'GET',
    headers: headers
});
const data = await response.json();
console.log(data);
```

```bash cURL
curl -X GET "https://api.respan.ai/api/credit-transactions/list/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```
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
const pageableResponse = await client.creditTransactions.creditTransactionsList();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.creditTransactions.creditTransactionsList();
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

<details><summary><code>client.creditTransactions.<a href="/src/api/resources/creditTransactions/client/Client.ts">creditTransactionsRetrieve</a>({ ...params }) -> Record&lt;string, unknown&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves detailed information about a specific credit transaction. All users can view transactions for their organization.

## Path parameters


- `id` *string* **required**: The unique identifier of the transaction to retrieve (e.g., `ct_1a2b3c4d5e6f7g8h`)


## Response fields


  Unique transaction identifier


  Subscription ID for the organization


  Organization's unique identifier (UUID format)


  Transaction amount in USD
  - Positive: Adds credits (purchase, grant, bonus)
  - Negative: Removes credits (adjustment, refund)


  Type of transaction:
  - `purchase` - Customer purchased credits
  - `grant` - Admin granted free credits
  - `adjustment` - Admin adjustment (positive or negative)
  - `refund` - Refund issued
  - `bonus` - Promotional or bonus credits


  When transaction was created (ISO 8601 format)


  Expiration date for time-limited credits (nullable)


  Human-readable description of the transaction


  Stripe payment intent ID (for purchases)


  Additional JSON metadata


## Response


```json 200 OK
{
  "id": "ct_1a2b3c4d5e6f7g8h",
  "organization_subscription": 42,
  "unique_organization_id": "8264a3f4-40c7-476a-97d1-96908127ea21",
  "amount": 100.0,
  "transaction_type": "grant",
  "created_at": "2025-12-27T10:30:00.000Z",
  "expires_at": null,
  "description": "Welcome bonus for new customer",
  "stripe_payment_intent_id": "",
  "metadata": {
    "contract_id": "ENT-2025-001",
    "sales_rep": "john@company.com"
  }
}
```

```json 401 Unauthorized
{
  "detail": "Your API key is invalid or expired"
}
```

```json 404 Not Found
{
  "detail": "Not found."
}
```


```python Python


transaction_id = "ct_1a2b3c4d5e6f7g8h"
url = f"https://api.respan.ai/api/credit-transactions/{transaction_id}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```typescript TypeScript
const transactionId = 'ct_1a2b3c4d5e6f7g8h';
const url = `https://api.respan.ai/api/credit-transactions/${transactionId}/`;
const headers = {
    'Authorization': 'Bearer YOUR_API_KEY'
};

const response = await fetch(url, {
    method: 'GET',
    headers: headers
});
const data = await response.json();
console.log(data);
```

```bash cURL
curl -X GET "https://api.respan.ai/api/credit-transactions/ct_1a2b3c4d5e6f7g8h/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```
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

## Conditions
<details><summary><code>client.conditions.<a href="/src/api/resources/conditions/client/Client.ts">listConditions</a>() -> Respan.ListConditionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of automation conditions for your organization.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

**Note:** Use your API Key (not JWT token) for all requests. You can find your API keys in the Respan platform under Settings > API Keys.

## Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | integer | Page number for pagination (default: 1) |
| `page_size` | integer | Number of items per page (default: 20) |
| `search` | string | Search conditions by name or slug |
| `condition_type` | string | Filter by condition type (e.g., `"single_log"`) |

## Examples

### Basic List Request


```python Python


url = "https://api.respan.ai/api/conditions/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY"
}

response = requests.get(url, headers=headers)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/conditions/" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


### With Pagination


```python Python
params = {
    "page": 1,
    "page_size": 10
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/conditions/?page=1&page_size=10" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


### Search Conditions


```python Python
params = {
    "search": "success",
    "condition_type": "single_log"
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

```bash cURL
curl -X GET "https://api.respan.ai/api/conditions/?search=success&condition_type=single_log" \
  -H "Authorization: Bearer YOUR_API_KEY"
```


## Response

**Status: 200 OK**


```json
{
  "results": [
    {
      "id": "cond-12345",
      "condition_slug": "success_logs",
      "name": "Successful Requests",
      "condition_type": "single_log",
      "description": "Matches spans with HTTP status code 200",
      "condition_policy": {
        "rules": [
          {
            "field": "status_code",
            "operator": "equals",
            "value": 200
          }
        ],
        "connector": "AND"
      },
      "unique_organization_id": "org-abc123",
      "created_at": "2025-01-15T10:00:00Z",
      "updated_at": "2025-01-15T10:00:00Z"
    }
  ],
  "count": 1,
  "next": null,
  "previous": null,
  "filters_data": {}
}
```


## Response Fields

### Condition Object

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique condition identifier (save this for creating automations) |
| `name` | string | Display name of the condition |
| `condition_slug` | string | URL-friendly identifier |
| `condition_type` | string | Type of condition (`"single_log"`) |
| `description` | string | Description of the condition |
| `condition_policy` | object | The condition policy with rules and connector |
| `unique_organization_id` | string | Organization identifier |
| `created_at` | string | ISO timestamp of creation |
| `updated_at` | string | ISO timestamp of last update |

### Pagination Object

| Field | Type | Description |
|-------|------|-------------|
| `count` | integer | Total number of conditions |
| `previous` | string | URL for previous page (null if first page) |
| `next` | string | URL for next page (null if last page) |
| `filters_data` | object | Currently applied filters |

**Note:** Save the `id` field from the response - you'll need it when creating the automation.

## Error Responses

### 401 Unauthorized

```json
{
  "detail": "Authentication credentials were not provided."
}
```

### 400 Bad Request

```json
{
  "detail": "Invalid page number"
}
```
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
await client.conditions.listConditions();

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

**requestOptions:** `ConditionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conditions.<a href="/src/api/resources/conditions/client/Client.ts">createCondition</a>({ ...params }) -> Respan.CreateConditionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new automation condition that defines which spans should trigger evaluations.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

**Note:** Use your API Key (not JWT token) for all requests. You can find your API keys in the Respan platform under Settings > API Keys.

## Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Display name for the condition |
| `condition_slug` | string | Unique identifier for the condition |
| `condition_type` | string | Must be `"single_log"` for online eval |
| `condition_policy` | object | JSON structure defining evaluation rules |

## Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `description` | string | Description of the condition |

## Condition Policy Structure

The `condition_policy` object contains:

- **`rules`** (array): Array of rule objects, each with:
  - `field` (string): Field to evaluate (e.g., `"status_code"`, `"latency"`, `"model"`)
  - `operator` (string): Comparison operator (see available operators below)
  - `value` (any): Value to compare against
- **`connector`** (string): How to combine rules (`"AND"` or `"OR"`)

## Available Operators

- `equals`, `not_equals`
- `greater_than`, `less_than`, `greater_than_or_equal`, `less_than_or_equal`
- `contains`, `not_contains`
- `in`, `not_in`

## Available Fields

- `status_code`: HTTP status code
- `latency`: Request latency in seconds
- `total_tokens`: Total token count
- `input_tokens`: Input token count
- `output_tokens`: Output token count
- `cost`: Request cost
- `model`: Model name
- Any custom metadata field

## Examples

### Single Rule Condition


```python Python


url = "https://api.respan.ai/api/conditions/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "name": "Successful Requests",
    "condition_slug": "success_logs",
    "condition_type": "single_log",
    "description": "Matches spans with HTTP status code 200",
    "condition_policy": {
        "rules": [
            {
                "field": "status_code",
                "operator": "equals",
                "value": 200
            }
        ],
        "connector": "AND"
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/conditions/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Successful Requests",
    "condition_slug": "success_logs",
    "condition_type": "single_log",
    "description": "Matches spans with HTTP status code 200",
    "condition_policy": {
      "rules": [
        {
          "field": "status_code",
          "operator": "equals",
          "value": 200
        }
      ],
      "connector": "AND"
    }
  }'
```


### Multiple Rules Condition


```python Python
data = {
    "name": "High Latency Errors",
    "condition_slug": "high_latency_errors",
    "condition_type": "single_log",
    "condition_policy": {
        "rules": [
            {
                "field": "status_code",
                "operator": "greater_than_or_equal",
                "value": 500
            },
            {
                "field": "latency",
                "operator": "greater_than",
                "value": 2.0
            }
        ],
        "connector": "AND"
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/conditions/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "High Latency Errors",
    "condition_slug": "high_latency_errors",
    "condition_type": "single_log",
    "condition_policy": {
      "rules": [
        {
          "field": "status_code",
          "operator": "greater_than_or_equal",
          "value": 500
        },
        {
          "field": "latency",
          "operator": "greater_than",
          "value": 2.0
        }
      ],
      "connector": "AND"
    }
  }'
```


### Condition with Custom Metadata Field


```python Python
data = {
    "name": "VIP Customer Requests",
    "condition_slug": "vip_customer_logs",
    "condition_type": "single_log",
    "condition_policy": {
        "rules": [
            {
                "field": "metadata.customer_tier",
                "operator": "equals",
                "value": "VIP"
            },
            {
                "field": "status_code",
                "operator": "equals",
                "value": 200
            }
        ],
        "connector": "AND"
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/conditions/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "VIP Customer Requests",
    "condition_slug": "vip_customer_logs",
    "condition_type": "single_log",
    "condition_policy": {
      "rules": [
        {
          "field": "metadata.customer_tier",
          "operator": "equals",
          "value": "VIP"
        },
        {
          "field": "status_code",
          "operator": "equals",
          "value": 200
        }
      ],
      "connector": "AND"
    }
  }'
```


## Response

**Status: 201 Created**


```json
{
  "id": "cond-12345",
  "name": "Successful Requests",
  "condition_slug": "success_logs",
  "condition_type": "single_log",
  "description": "Matches spans with HTTP status code 200",
  "condition_policy": {
    "rules": [
      {
        "field": "status_code",
        "operator": "equals",
        "value": 200
      }
    ],
    "connector": "AND"
  },
  "unique_organization_id": "org-abc123",
  "created_at": "2025-01-15T10:00:00Z",
  "updated_at": "2025-01-15T10:00:00Z"
}
```


## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique condition identifier (save this for creating automations) |
| `name` | string | Display name of the condition |
| `condition_slug` | string | URL-friendly identifier |
| `condition_type` | string | Type of condition (`"single_log"`) |
| `description` | string | Description of the condition |
| `condition_policy` | object | The condition policy with rules and connector |
| `unique_organization_id` | string | Organization identifier |
| `created_at` | string | ISO timestamp of creation |
| `updated_at` | string | ISO timestamp of last update |

## Error Responses

### 400 Bad Request

```json
{
  "condition_policy": [
    "Invalid operator 'invalid_op' for field 'status_code'"
  ]
}
```

### 401 Unauthorized

```json
{
  "detail": "Authentication credentials were not provided."
}
```

### 422 Unprocessable Entity

```json
{
  "condition_type": [
    "Condition type must be 'single_log' for online evaluation automations"
  ]
}
```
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
await client.conditions.createCondition({
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConditionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Automations
<details><summary><code>client.automations.<a href="/src/api/resources/automations/client/Client.ts">createAutomation</a>({ ...params }) -> Respan.CreateAutomationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an online evaluation automation that automatically runs evaluators on spans matching specified conditions.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

**Note:** Use your API Key (not JWT token) for all requests. You can find your API keys in the Respan platform under Settings > API Keys.

## Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `automation_slug` | string | Unique identifier for the automation |
| `name` | string | Human-readable name for the automation |
| `automation_type` | string | Must be `"online_eval"` for evaluation automations |
| `condition` | string | ID of the condition (from Create Condition endpoint) |
| `evaluator_ids` | array[string] | Array of evaluator UUIDs to run (from List Evaluators endpoint) |
| `configuration.sampling_rate` | number | Sampling rate between 0.0-1.0 (e.g., 0.1 = 10%) |

## Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `is_enabled` | boolean | Whether automation is active (default: `false`) |

## Validation Rules

- `evaluator_ids` must not be empty
- All evaluator IDs must exist and belong to your organization
- `sampling_rate` must be between 0.0 and 1.0
- `automation_type` must be `"online_eval"` for evaluation automations
- Condition must be of type `"single_log"` (aggregation not yet supported)

## Examples

### Basic Automation (10% Sampling)


```python Python


url = "https://api.respan.ai/api/automations/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

data = {
    "automation_slug": "prod_quality_monitor",
    "name": "Production Quality Monitor",
    "automation_type": "online_eval",
    "condition": "cond-12345",
    "evaluator_ids": [
        "eval-quality-uuid",
        "eval-safety-uuid"
    ],
    "is_enabled": True,
    "configuration": {
        "sampling_rate": 0.1
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/automations/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "automation_slug": "prod_quality_monitor",
    "name": "Production Quality Monitor",
    "automation_type": "online_eval",
    "condition": "cond-12345",
    "evaluator_ids": [
      "eval-quality-uuid",
      "eval-safety-uuid"
    ],
    "is_enabled": true,
    "configuration": {
      "sampling_rate": 0.1
    }
  }'
```


### Cost-Effective Monitoring (1% Sampling)


```python Python
data = {
    "automation_slug": "budget_eval",
    "name": "Budget-Friendly Evaluation",
    "automation_type": "online_eval",
    "condition": "cond-12345",
    "evaluator_ids": [
        "eval-quality-uuid"
    ],
    "is_enabled": True,
    "configuration": {
        "sampling_rate": 0.01
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/automations/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "automation_slug": "budget_eval",
    "name": "Budget-Friendly Evaluation",
    "automation_type": "online_eval",
    "condition": "cond-12345",
    "evaluator_ids": [
      "eval-quality-uuid"
    ],
    "is_enabled": true,
    "configuration": {
      "sampling_rate": 0.01
    }
  }'
```


### Full Evaluation (100% Sampling)


```python Python
data = {
    "automation_slug": "vip_customer_eval",
    "name": "VIP Customer Evaluation",
    "automation_type": "online_eval",
    "condition": "cond-vip-customer",
    "evaluator_ids": [
        "eval-comprehensive-uuid"
    ],
    "is_enabled": True,
    "configuration": {
        "sampling_rate": 1.0
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/automations/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "automation_slug": "vip_customer_eval",
    "name": "VIP Customer Evaluation",
    "automation_type": "online_eval",
    "condition": "cond-vip-customer",
    "evaluator_ids": [
      "eval-comprehensive-uuid"
    ],
    "is_enabled": true,
    "configuration": {
      "sampling_rate": 1.0
    }
  }'
```


### Disabled Automation (Created but Not Active)


```python Python
data = {
    "automation_slug": "test_automation",
    "name": "Test Automation",
    "automation_type": "online_eval",
    "condition": "cond-12345",
    "evaluator_ids": [
        "eval-quality-uuid"
    ],
    "is_enabled": False,
    "configuration": {
        "sampling_rate": 0.1
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X POST "https://api.respan.ai/api/automations/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "automation_slug": "test_automation",
    "name": "Test Automation",
    "automation_type": "online_eval",
    "condition": "cond-12345",
    "evaluator_ids": [
      "eval-quality-uuid"
    ],
    "is_enabled": false,
    "configuration": {
      "sampling_rate": 0.1
    }
  }'
```


## Response

**Status: 201 Created**


```json
{
  "id": "auto-eval-001",
  "automation_slug": "prod_quality_monitor",
  "name": "Production Quality Monitor",
  "automation_type": "online_eval",
  "condition": {
    "id": "cond-12345",
    "condition_slug": "success_logs",
    "name": "Successful Requests",
    "condition_type": "single_log"
  },
  "evaluator_ids": [
    "eval-quality-uuid",
    "eval-safety-uuid"
  ],
  "evaluator_details": [
    {
      "id": "eval-quality-uuid",
      "name": "Response Quality Evaluator",
      "evaluator_slug": "response_quality",
      "eval_class": "respan_custom_evaluator"
    },
    {
      "id": "eval-safety-uuid",
      "name": "Safety Check",
      "evaluator_slug": "safety_check",
      "eval_class": "respan_custom_evaluator"
    }
  ],
  "is_enabled": true,
  "configuration": {
    "evaluator_ids": [
      "eval-quality-uuid",
      "eval-safety-uuid"
    ],
    "sampling_rate": 0.1
  },
  "created_at": "2025-01-15T10:30:00Z",
  "updated_at": "2025-01-15T10:30:00Z"
}
```


## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique automation identifier |
| `automation_slug` | string | URL-friendly identifier |
| `name` | string | Display name of the automation |
| `automation_type` | string | Type of automation (`"online_eval"`) |
| `condition` | object | Condition object with details |
| `evaluator_ids` | array[string] | List of evaluator UUIDs |
| `evaluator_details` | array[object] | Detailed information about each evaluator |
| `is_enabled` | boolean | Whether the automation is active |
| `configuration` | object | Configuration including sampling rate |
| `created_at` | string | ISO timestamp of creation |
| `updated_at` | string | ISO timestamp of last update |

## How It Works

1. **Condition Evaluation**: Incoming spans are evaluated against the specified condition
2. **Sampling**: Spans that match the condition are sampled based on `sampling_rate`
3. **Async Evaluation**: Sampled spans are queued for evaluation (doesn't block the pipeline)
4. **Score Creation**: Evaluators run and scores are saved to the database
5. **Dashboard Visibility**: Scores appear in the existing scores dashboard at `/api/scores/`

## Important Notes

- Evaluation runs **asynchronously** and doesn't impact latency
- Sampling reduces evaluation costs while maintaining statistical significance
- Multiple evaluators can run on the same span
- Scores are accessible via the standard Scores API
- Online eval automations **do not** send notifications (use regular automations for alerts)

## Error Responses

### 400 Bad Request

```json
{
  "evaluator_ids": [
    "Evaluators not found: invalid-uuid-123"
  ]
}
```

### 400 Bad Request - Invalid Sampling Rate

```json
{
  "configuration": {
    "sampling_rate": [
      "Sampling rate must be between 0.0 and 1.0"
    ]
  }
}
```

### 400 Bad Request - Empty Evaluator List

```json
{
  "evaluator_ids": [
    "At least one evaluator is required"
  ]
}
```

### 401 Unauthorized

```json
{
  "detail": "Authentication credentials were not provided."
}
```

### 404 Not Found - Condition

```json
{
  "condition": [
    "Condition not found: cond-invalid"
  ]
}
```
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
    "key": "value"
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

**request:** `Record<string, unknown>` 
    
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

Updates specific fields of an existing automation. Use this to enable/disable automations, change sampling rates, or update evaluator lists.

## Authentication

All endpoints require API key authentication:

```bash
Authorization: Bearer YOUR_API_KEY
```

**Note:** Use your API Key (not JWT token) for all requests. You can find your API keys in the Respan platform under Settings > API Keys.

## Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `automation_id` | string | The unique ID or slug of the automation to update |

## Request Body

All fields are optional - only include the fields you want to update.

| Field | Type | Description |
|-------|------|-------------|
| `is_enabled` | boolean | Whether automation is active |
| `configuration.sampling_rate` | number | Sampling rate between 0.0-1.0 |
| `evaluator_ids` | array[string] | Array of evaluator UUIDs to run |

## Examples

### Enable/Disable Automation


```python Python


automation_id = "auto-eval-001"
url = f"https://api.respan.ai/api/automations/{automation_id}/"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

# Disable automation
data = {
    "is_enabled": False
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/automations/auto-eval-001/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "is_enabled": false
  }'
```


### Update Sampling Rate


```python Python
# Update sampling rate to 20%
data = {
    "configuration": {
        "sampling_rate": 0.2
    }
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/automations/auto-eval-001/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "configuration": {
      "sampling_rate": 0.2
    }
  }'
```


### Update Evaluator List


```python Python
# Add a new evaluator to the list
data = {
    "evaluator_ids": [
        "eval-quality-uuid",
        "eval-safety-uuid",
        "eval-hallucination-uuid"
    ]
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/automations/auto-eval-001/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "evaluator_ids": [
      "eval-quality-uuid",
      "eval-safety-uuid",
      "eval-hallucination-uuid"
    ]
  }'
```


### Update Multiple Fields


```python Python
# Update multiple fields at once
data = {
    "is_enabled": True,
    "configuration": {
        "sampling_rate": 0.15
    },
    "evaluator_ids": [
        "eval-quality-uuid"
    ]
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/automations/auto-eval-001/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "is_enabled": true,
    "configuration": {
      "sampling_rate": 0.15
    },
    "evaluator_ids": [
      "eval-quality-uuid"
    ]
  }'
```


### Reduce Sampling Rate for Cost Savings


```python Python
# Reduce from 10% to 1% sampling
data = {
    "configuration": {
        "sampling_rate": 0.01
    }
}

response = requests.patch(url, headers=headers, json=data)
print(response.json())
```

```bash cURL
curl -X PATCH "https://api.respan.ai/api/automations/auto-eval-001/" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "configuration": {
      "sampling_rate": 0.01
    }
  }'
```


## Response

**Status: 200 OK**


```json
{
  "id": "auto-eval-001",
  "automation_slug": "prod_quality_monitor",
  "name": "Production Quality Monitor",
  "automation_type": "online_eval",
  "condition": {
    "id": "cond-12345",
    "condition_slug": "success_logs",
    "name": "Successful Requests",
    "condition_type": "single_log"
  },
  "evaluator_ids": [
    "eval-quality-uuid"
  ],
  "evaluator_details": [
    {
      "id": "eval-quality-uuid",
      "name": "Response Quality Evaluator",
      "evaluator_slug": "response_quality",
      "eval_class": "respan_custom_evaluator"
    }
  ],
  "is_enabled": true,
  "configuration": {
    "evaluator_ids": [
      "eval-quality-uuid"
    ],
    "sampling_rate": 0.15
  },
  "created_at": "2025-01-15T10:30:00Z",
  "updated_at": "2025-01-15T11:00:00Z"
}
```


## Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique automation identifier |
| `automation_slug` | string | URL-friendly identifier |
| `name` | string | Display name of the automation |
| `automation_type` | string | Type of automation (`"online_eval"`) |
| `condition` | object | Condition object with details |
| `evaluator_ids` | array[string] | Updated list of evaluator UUIDs |
| `evaluator_details` | array[object] | Detailed information about each evaluator |
| `is_enabled` | boolean | Updated enabled status |
| `configuration` | object | Updated configuration including sampling rate |
| `created_at` | string | ISO timestamp of creation |
| `updated_at` | string | ISO timestamp of last update |

## Update Behavior

- **Partial Updates**: Only the fields you provide will be updated
- **Configuration Merging**: The `configuration` object is merged with existing values
- **Evaluator List Replacement**: Providing `evaluator_ids` replaces the entire list (not appended)
- **Validation**: All validation rules from the create endpoint apply to updates

## Error Responses

### 400 Bad Request - Invalid Evaluator

```json
{
  "evaluator_ids": [
    "Evaluators not found: invalid-uuid-123"
  ]
}
```

### 400 Bad Request - Invalid Sampling Rate

```json
{
  "configuration": {
    "sampling_rate": [
      "Sampling rate must be between 0.0 and 1.0"
    ]
  }
}
```

### 400 Bad Request - Empty Evaluator List

```json
{
  "evaluator_ids": [
    "At least one evaluator is required"
  ]
}
```

### 401 Unauthorized

```json
{
  "detail": "Authentication credentials were not provided."
}
```

### 404 Not Found

```json
{
  "detail": "Automation not found"
}
```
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
    automation_id: "automation_id",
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

