目前提供的api有

```python
import atx
d=atx.connect()
# 缓存控制实例的信息
d.attach(package=None, activity=None, resource_path=None, instance=None, display_id=None, identity=None)

d.swipe(startx,starty,endx,endy) # 滑动
d.type(u"文字") # 机房机器支持输入中/英文，非机房机器只支持英文
d.clear_type() # 清除输入信息
d.click(x,y,delay) # 点击、延迟多久点击
d.tap(x,y,delay) # 点击、延迟多久点击

# 如果d.attach设置了，那么直接key=文件名
# 全路径点击的话local_object_path
# 失败不会报错
d.try_tap_image(key=None, local_object_path=None, timeout=0.6, frequency=0.3, delay=0) 
 
# 用法同上，失败会报错，中止流程，更多次的尝试
d.tap_image() 

#  判断图片是否存在
d.exists(key=None, local_object_path=None, delay=0)

# 等待图片出现
d.wait_image(key=None)

# 试图点击文字，full_match表示必须文字信息完全一致
d.try_tap_text(text="", timeout=0.6, frequency=0.3, delay=0, full_match=True)

# 用法同上，失败会报错，中止流程
d.tap_text(text="", timeout=15, frequency=0.3, delay=0, full_match=True)

# 找到全部包含目标文字的信息
d.find_text(text="")

# 一次检查，判断文字存不存在
d.exists_text(text="")

d.stop() # 关闭当前实例子

# 物理按键返回
d.back()

# 双击返回
d.double_back()

# 桌面
d.home()

# 获得当前页面
d.current_activity()

# 判断当前页面是是不是XXX
d.assert_activity(activity, delay=2)

# 获取当前应用 package，activity等
d.current_app()

# 机房机器,当前实例
d.current_instance()

# 当前视图中是否存在viewid为identity的view
d.exists_id(identity)

# 是否存在简单弹窗
d.exists_cover()

# 简单弹窗数量
d.top_window_count()

# 执行su命令
d.su(["pm","list"])

# 主动抛出错误中止流程，错误会在report中有记录
d.throw(error="message")

# 记录信息，不影响操作流程
d.info("message")

```

注意，每次点击或者操作，我这边都留了一个反应时间，外部写代码不用加sleep

报告可以这样打开

```python
@report(level=consts.LEVEL_DEFAULT)
def template(d, ctx):
    pass
```

LEVEL_NONE 不做任何报告

LEVEL_DEFAULT 存报告json

LEVEL_HTML 存网页版报告


