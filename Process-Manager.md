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
