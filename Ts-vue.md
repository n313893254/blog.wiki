###  基本类型

- Boolean `let value: boolean = false`

- Number `let value: number = 1`

- String: `let value: string = 'poi'`

- Array: `let array: number[] = [1, 2]`

- Object: `let obj: object = { id: 'cluster'}`

- Tuple： 类似于解构， `let x: [string, number] = ['poi', 1]`

- Enum:  

  ```tsx
  enum COLOR {
    RED = 'red',
    GREEN = 'green',
    BLUE = 'blue',
  }
  
  const color: string = COLOR.RED // 'red'
  ```

- Any: 任意类型 `let temp: any = 'sss'`

- Void：无类型，函数无返回时使用 

  ```js
  function warnUser(): void {
      alert("This is my warning message");
  }
  ```

- NULL `let n: null = null`

- Undefined `let u: undefined = undefined`

- Never  用于异常抛出

  ```tsx
  function error(message: string): never {
      throw new Error(message);
  }
  ```

### 操作符

- |  联合类型   `const driver: Driver | null = null`
- !   非空断言
- &  交叉类型 `let result = <T & U>{};`



### 类型断言

- 前面加尖括号

  ```tsx
  let strLength: number = (<string>someValue).length;
  ```

- 后面加as ( jsx 只能用这种 )

  ```tsx
  let strLength: number = (someValue as string).length;
  ```

  

### 接口

- `?` 代表可选属性
- readonly 表示只读属性

```tsx
interface SquareConfig {
  color?: string;
  width?: number;
  readonly y: number;
  getSum: (x: number, y: number) => number;
}
```



### 函数

- 可选参数 `(a?: string) => string`
- 默认参数 `(a = 'poi') => a`
- 剩余参数 `(…arguments?: string[]) => string`

### 类型推断

### 模块化

- 项目内部

```tsx
import { IHomeState } from '@/store/homeStore';

export interface RootState {
  homeStore: IHomeState;
}
```

- 使用项目外部库

  - 这个库本身就export出来，可以直接引用

    ```tsx
    import { MutationTree, ActionTree } from 'vuex';
    ```

  - https://microsoft.github.io/TypeSearch/ 去搜索，有合适的可以直接 yarn add @types/xxxx

  - 自己写或者用any

### 命名空间

```tsx
declare namespace D3 {
  export interface Selectors {
    select: {
        (selector: string): Selection;
        (element: EventTarget): Selection;
    };
  }
}

const selector: D3.Selectors = xxxx
```

### 需要了解的东西

- 泛型
- 声明合并

### TSLint

```json
    "plugins": [
      {
        "name": "typescript-tslint-plugin",
        "alwaysShowRuleFailuresAsWarnings": false,
        "ignoreDefinitionFiles": true,
        "configFile": "./tslint.json",
        "suppressWhileTypeErrorsPresent": false
      }
    ]
```



### 10. 参考链接

> https://www.typescriptlang.org/docs/handbook/basic-types.html 官方文档
>
> https://daief.tech/2019-02-12/happy-vue-with-typescript.html 用 TypeScript 来写 Vue！
>
> https://github.com/Armour/vue-typescript-admin-template 使用vue-ts 的例子
>
> https://github.com/vuejs/vue-class-component vue转换成对象写法
>
> https://github.com/kaorun343/vue-property-decorator vue 装饰器
>
> https://github.com/ktsn/vuex-class vuex装饰器



