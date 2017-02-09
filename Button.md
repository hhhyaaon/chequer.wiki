# 实例
```
import Button from 'chquer/components/button';

// React Componnt 
render(){
    return (
        <Button>default</Button>
    )
}
```

# Props
| 字段名  | 类型   | 默认值    | 说明  |
|:----- |:------|:-----|:------|
| type   | string | default | 按钮类型，可选值：`default`、`primary`、`minor`|
| shape  | string | default | 按钮形状，可选值：`default`、`circle` |
| size   | string | default | 按钮大小，可选值：`small`、`default`、`large` |
| disabled | bool | false   | 是否禁用 |
| className | string/object | 无 | 按钮外层自定义样式 |
| iconType | string | 无 | 带图标的按钮，可选值为`Icon`组件type可选值，`Icon`使用说明 |
| onClick  | function | 无 | 点击按钮响应事件 |


