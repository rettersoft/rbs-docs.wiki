# RBS Process Management Service

This service is for managing processes with pre-defined expandable life-cycles.

## How It Works

PM has step by step process definitions and all other services are able to start an instance of those processes.

## Models

```typescript
type Parameters = { [key: string]: any }
type Direction = [from: string, to: string]

interface StepTimeout {
    seconds: number
    jump: string
}

interface Step {
    id: string

    action?: string // * required for all service steps. do not set if it's not a service step
    actionCallback?: string // * required for handling async service steps
    actionFailureCallback?: string // * required for handling failed async service steps
    actionRollback?: string // * must be provided if rollback is possible
    service?: string // * targetServiceId
    rollbackOnFailure?: boolean
    rollback?: boolean
    skip?: boolean

    errorPath?: string // * path for error in service response
    inputPath?: string // * path to send to the service
    outputPath?: string // * filters service response
    resultPath?: string // * where to put service response
    parameters?: Parameters // * customized service input
    st?: Parameters // * "select transform" manipulations

    config?: Parameters // * extra information specifically for the service
    timeout?: StepTimeout // * where to jump if service timed out
    wait?: number // * wait in seconds before calling the service
    retry?: number // * wait in seconds before calling the service
}

interface StepRelation {
    direction: Direction
    conditions?: string // * executes via RBS Rule Engine
}

interface StepByStep {
    steps: Step[]
    flow: StepRelation[]
}

interface Execution {
    processId?: string
    executionId?: string
    diagram?: string
    data?: StepByStep
    token?: string
    step?: Step
    index?: number
    retry?: number
    status?: string
}
```

## Methods

PM works asynchronously. When it comes to a step execution, it fires an event for a target service or another process to wait until it completes execution.

### rbs.process.request.LIST

There is no parameter to filter processes yet!

### rbs.process.request.EXECUTIONS

```typescript
{
    "processId": string
}
```

### rbs.process.request.START

If you don't send executionId, a sortable unique value will be assigned automatically.

```typescript
{
    "processId": string,
    "executionId"?: string,
    "payload": {
        [key: string]: any
    }
}
```

### rbs.process.request.START_EXPRESS

If you want to start an execution and retrieve the final output, please use START_EXPRESS mode.

```typescript
{
    "processId": string,
    "executionId"?: string,
    "payload": {
        [key: string]: any
    },
    "timeout"?: 5000 // optional timeout for execution
    "interval"?: 1000 // sleep before polling current status of execution
}
```

### rbs.process.request.UPSERT

```typescript
Process {
    "processId": string
    "data": string
}
```

### rbs.process.request.ADD_EVENT

```typescript
Process {
    "processId": string
    "event": string
}
```

### rbs.process.request.REMOVE_EVENT

```typescript
Process {
    "processId": string
    "event": string
}
```

### rbs.process.request.GET_EXECUTION

Returns details of an execution and step by step logs.

```typescript
{
    "processId": string
    "executionId": string,
}
```

### rbs.process.request.STOP

```typescript
{
    "processId": string
    "executionId": string,
}
```

## DIRECTIVES

### $$

Returns full "state".

### $$.USER_ID, $$.USER

Returns current "userId".

### $$.TIMESTAMP

Returns current timestamp in millisecond.

### $$.ULID

Returns a unique sortable string in ULID format.

### $$.UUID

Returns a unique string in UUID format.

### $$.APPEND(path: any, target?: any[])

Pushes new values into an array.
If you do not provide an array as last parameter, it will push data into an empty array.

### $$.BASE64(val: any)

Converts input to base64 string.

### $$.BCRYPT(s: string, salt?: string)

Creates a hash with "bcrypt" algorithm.
Salt parameter is optional.

### $$.BCRYPT_COMPARE(s: string, hash: string)

Compares a string with a possible hash value.

### $$.CONCAT(separator: string, s1: string, s2: string, s3?: string, ...)

Concatenate multiple strings into a single string by separator.

### $$.CONCAT(type: 'ARRAY!', a1: array, a2: array, a3?: array, ...)

Concatenate multiple arrays into a single array.

### $$.DATE(method: string, ts: string | number, param1?: any, param2?: any, ...)

Calls a method on "date-fns" library and returns output directly.

### $$.LENGTH(param1: string | array)

Return length of a string or an array.

### $$.MERGE

Merges multiple objects into a single object.
It uses "Object.assign" so it doesn't support deep copy.

### $$.MD5(s1: string, s2?: string, ...)

Creates a hash with "md5" algorithm.
If you provide multiple strings, first it will join them together by "#" then create the hash.

### $$.MODE(s: string, n?: number)

Calculates shard of a string for "n" number of options.
If you do not provide "n", it will assume as 100.

### $$.OR(v1: any, v2: any, v3?: any)

Returns first logically "true" parameter.

### $$.POP(a: array)

Returns last element of an array.

### $$.RANDOM(l: length)

Returns a alphanumeric random string.
You can set length of the string by "l" parameter.

### $$.SPLIT(s:string, separator?: string)

Splits a string into an array by separator.
If you do not provide separator value, it will use empty string as ''.

### $$.SPREAD

Works as MERGE but with SPREAD, you can also use object arrays.
In that case, it will merge each object in that array.

### $$.VTL(template: string, params: object)

Returns a string by filling out the template with parameters.

## COMPONENTS

### Service Calls

It's possible to make service calls in two ways: synchronous and asynchronous.

Synchronous service calls make RBS request/event actions to RBS services and receive their responses right away.
Asynchronous service calls make RBS request/event actions to RBS services and wait for asynchronous responses through RBS actions.

### CoDB Operations

PM supports 3 CoDB actions: GET_DOCUMENT, PUT_DOCUMENT and LIST_COLLECTION.

### Interacting With Other Processes

It's possible to start other processes from a process.
Just make sure you do not cause an infinite loop in your n-level process executions.
PM checks only first two levels to prevent infinite loops.

### Validation

PM has full "joi" validation library support.
You can build simple and advanced validation models to validate your data.

### Working With Dates

PM has full "date-fns" library support.
You can manipulate and format your data even if it's a date type.

### Run Your Native Codes

PM has two different native code support: Javascript and SelectTransform library.
Both engines run in a private sandbox and it doesn't allow accessing anything remotely.

Make sure your code works standalone with no module dependencies.
If you need dependencies, you can put them in your Javascript code as functions.
But they still wouldn't be able to access remote resources.

### Testing Processes

PM has methods to start processes as well as calling RBS actions.
Thus, you can start processes with or without payload and track them just like SDK implementations do on client-side.

To be able to test / debug an existing process, first you need to start the process via **rbs.process.request.START** or **rbs.process.request.START_EXPRESS**.
After that, you will have a valid execution ID to track its progress.

Main approach is to see which steps the process has been going through and how the state changes through those steps.
In express mode, you will have operational data as response but in normal mode,
you need to call **rbs.process.request.GET_EXECUTION** yourself to retrieve that information.
When you have current value and steps, you can call **rbs.process.request.STEP** to see how many times that step has been executed within their input and output values.

Once you collect all the required data, you can easily check their attributes to see if they match certain values.

```pseudo
[START_A_PROCESS]

[GET_EXECUTION_DETAILS_IN_A_LOOP]

    [FETCH_STEP_DETAILS_IN_LOOP]

    [ASSERT_VALUES_IN_LOOP]

[CHECK_RESULTS]
```
