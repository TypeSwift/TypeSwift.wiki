| TypeScript Type | Swift Type |
|-----------------|------------|
| string          | String     |
| boolean         | Bool       |
| number          | Double     |
| any             | Any        |
| void            | Void       |
| undefined       | Optional   |
| null            | Optional   |
| Array<T>        | [T]        |
| T[]             | [T]        |

#### TypeMap

```ts
export const typeMap: { [key: string]: string } = {
  'string': 'String',
  'boolean': 'Bool',
  'number': 'Double',
  'any': 'Any',
  'void': 'Void',
  'undefined': 'Optional',
  'null': 'Optional',
};
```
