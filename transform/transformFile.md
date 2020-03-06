# transformFile

```ts
interface TransformFileOptions {
    /**
     * The encoding of the source file
     * @default utf8
     */
    encoding?: string;
    /**
     * Transform reducers
     */
    reducers?: TransformReducer[];
    /**
     * The file composer that generates the final content
     */
    composer?: Composer;
}

/**
 * Generate the API reference from the source
 * file and output it to destination file
 */const transformFile: (source: string, destination: string, options?: TransformFileOptions | undefined) => Promise<void>;
```
