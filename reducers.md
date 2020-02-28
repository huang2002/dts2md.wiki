# reducers

```ts
/**
 * Each transform reducer transforms
 * the code in some way
 * (built-in reducers are introduced below)
 */
type TransformReducer = (code: string) => string;

/**
 * The namespace of built-in transform reducers
 */
namespace Reducers {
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
     * Remove prefixes
     */
    const rmDeclare: TransformReducer;
    /**
     * Remove inline comments (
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
     * Remove extra line breaks
     */
    const rmExtraBreaks: TransformReducer;
}
```
