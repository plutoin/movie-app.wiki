[CSS entities in numeric order](https://stackoverflow.com/questions/190396/adding-html-entities-using-css-content)

HTML의 특수문자를 CSS content 속성에 어떻게 작성할 수 있는가

- HTML에서는 `&nbsp`를 통해 작성할 수 있으나 CSS에서는 불가능

```css
.container a:before {
  content: '&nbsp;';
}
```

해결

- unicode를 이용해 사용 가능
    - [참고 링크](http://www.evotech.net/blog/2007/04/named-html-entities-in-numeric-order/)