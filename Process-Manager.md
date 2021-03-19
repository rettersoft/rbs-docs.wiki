# RBS Process Management Service

This service is for managing processes with pre-defined expandable life-cycles.

## How It Works

PM has step by step process definitions and all other services are able to start an instance of those processes.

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
