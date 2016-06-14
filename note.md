# note
 全局提醒，警示, 非pop式

![](https://img.alicdn.com/tps/TB17mzwKpXXXXXCaXXXXXXXXXXX-356-629.png)

## Simple Usage

  ```
      <Note message='当前年假余额10天' type='warning' closeText='查看详情'/>

  ```
## Props

### type
    
描述：通知类型 `message` `warning`

类型：string

默认：`message`

必选：否
    
### closable
    
描述：true  提醒可关闭,配置后会出现关闭按钮, false 提醒看详情,配置后会出现右导航箭头
    
类型：Boolean

默认：false

必选：否
    
### closeText
    
描述：关闭文案

类型：string

默认：''

必选：否
    
### message
    
描述：通知正文

类型：string

默认：''

必选：是
    
### onClose
    
描述：关闭回调

类型：Function

默认：Context.noop

必选：否

## APIs

### doClose

关闭提示


