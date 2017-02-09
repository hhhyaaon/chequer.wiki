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
使用时，通过设置props的type属性，显示不同的图标。

## 关于定义iconfont
Icon使用的字体图标使用[阿里矢量图标库生成](http://www.iconfont.cn/)

# Props
| 字段名  | 类型   | 默认值    | 说明  |
|:----- |:------|:-----|:------|
| type   | string | default | 按钮类型，可选值：`default`、`primary`、`minor`|


