# transformGlob

```ts
interface TransformGlobResult {
    /**
     * The path of the source file
     */
    source: string;
    /**
     * The path of the destination file
     */
    destination: string;
    /**
     * The file name
     */
    name: string;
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
}

/**
 * Transform multiple files using glob
 * (using `fast-glob` package internally)
 */
const transformGlob: (glob: string | string[], options?: TransformGlobOptions) => Promise<TransformGlobResult[]>;
```
