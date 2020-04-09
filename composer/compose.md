# compose

```ts
/**
 * Composers accept the source file name and
 * transformed code, and generate the content
 * of correspoding document file
 */type Composer = (name: string, code: string) => string;

/**
 * Default composer that generate
 * files in the format below:
 *
 * # ${name}
 *
 * ```ts
 * ${code}
 * ```
 *
 */const compose: Composer;
```
