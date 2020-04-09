# transformCode

```ts
/**
 * Default reducers
 */const defaultReducers: TransformReducer[];

/**
 * Transform the source code using specific reducers
 * (the reducers are applied from first to last, so
 * the order of them may affect the final result)
 */const transformCode: (source: string, reducers?: TransformReducer[]) => string;
```
