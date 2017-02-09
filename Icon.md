# 实例
```
import Button from 'chquer/components/icon';

// React Componnt 
render(){
    return (
        <Icon type='tick-circle'>错误</Icon>
    )
}
```

# 使用说明
Icon通过伪类显示iconfont图标，Icon显示的图片与iconfont定义的类名一一对应
类名定义方式如下：
```
.chq-ico-[type]:before {
    content: "\e65c";
}
```


# Props
| 字段名  | 类型   | 默认值    | 说明  |
|:----- |:------|:-----|:------|
| type   | string | default | 按钮类型，可选值：`default`、`primary`、`minor`|


