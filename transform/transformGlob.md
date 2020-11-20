# transformGlob

```ts
interface TransformGlobResult {
    entries: TransformEntry[];
    indexFile?: string;
}

interface TransformGlobOptions extends TransformFileOptions {
    /**
     * Options passed to `fast-glob` package
     */
    globOptions?: fastGlob.Options;
    /**
     * The root directory of input files
     */
    inputRoot?: string;
    /**
     * The root directory of output files
     */
    outputRoot?: string;
    /**
     * The index file name
     * (only generates the index file
     * if this option is given)
     */
    indexFile?: string;
    /**
     * The index file composer
     */
    indexComposer?: IndexComposer;
}

/**
 * Transform multiple files using glob
 * (using `fast-glob` package internally)
 */
const transformGlob: (glob: string | string[], options?: TransformGlobOptions) => Promise<{
    entries: TransformEntry[];
    indexFile: string | undefined;
}>;
```
