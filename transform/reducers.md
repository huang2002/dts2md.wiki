# reducers

```ts
/**
 * Each transform reducer transforms
 * the code in some way
 * (built-in reducers are introduced below)
 */type TransformReducer = (code: string) => string;

/**
 * The namespace of built-in transform reducers
 */namespace Reducers {
    /**
     * Remove import statements
     */
    const rmImportStmt: TransformReducer;
    /**
     * Remove dynamic imports
     */
    const rmDynamicImport: TransformReducer;
    /**
     * Remove export prefixes
     */
    const rmExport: TransformReducer;
    /**
     * Remove triple-slash references
     */
    const rmRef: TransformReducer;
    /**
     * Remove declare prefixes
     */
    const rmDeclare: TransformReducer;
    /**
     * Remove private properties/methods
     */
    const rmPrivate: TransformReducer;
    /**
     * Remove inline comments
     */
    const rmInlineComments: TransformReducer;
    /**
     * Remove white spaces at the top of the file
     */
    const rmStartSpaces: TransformReducer;
    /**
     * Remove white spaces at the bottom of the file
     */
    const rmEndSpaces: TransformReducer;
    /**
     * Transform break marks to line breaks
     * (a break mark is a block comment that only
     * contains "dts2md break"; note that if the
     * type declaration files are generated from
     * your ts files by typescript compiler, you
     * may need to use block comments starting
     * with double stars(/**) to prevent marks
     * from being removed by the compiler)
     */
    const transformBreaks: TransformReducer;
    /**
     * Remove all line breaks
     * (you can place this reducer after all other
     * removal reducers and append `transformBreaks`
     * after this to transform break marks to line
     * breaks while removing other line breaks created
     * by other removal reducers)
     */
    const rmLineBreaks: TransformReducer;
}
```
