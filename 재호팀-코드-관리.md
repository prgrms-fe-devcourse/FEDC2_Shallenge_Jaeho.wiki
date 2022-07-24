<table>
  <tr>
    <td align="center">
      <img src="https://static.cdnlogo.com/logos/e/14/eslint.svg" width="100px;" alt="ESLint"/>
    </td>
    <td align="center">
      <img src="https://prettier.io/icon.png" width="100px;" alt="Prettier"/>
    </td>
    <td align="center">
      <img src="https://user-images.githubusercontent.com/773481/74965961-3f427880-5427-11ea-92b3-1a74c7e15db1.png" width="100px;" alt="git hooks"/>
    </td>
  </tr>
  <tr>    
    <td align="center">
        <div>ESlint</div>
    </td>
    <td align="center">
        <div>Prettier</div>
    </td>
    <td align="center">
        <div>git hooks</div>
    </td>
  </tr>
</table>


# prettier
```
{
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false,
  "semi": true,
  "singleQuote": false,
  "quoteProps": "consistent",
  "trailingComma": "es5",
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "lf"
}

```

# eslint
- "import/order"를 사용하여 import문 정렬
- "recommand" 규칙 사용
- "typescript" tslint

## git hooks

- huksy를 사용하여 git hooks를 적용했습니다.
- lint-staged를 사용해 staging 상태의 파일을 lint,포매팅을 했습니다.
```
  "lint-staged": {
    "*.{ts,tsx}": [
      "prettier --write",
      "eslint --fix"
    ]
  }
```