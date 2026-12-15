# 基于SpringBoot+Vue的玩具商城系统设计与开发

**项目编号** `A-177`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-177，基于SpringBoot+Vue的玩具商城系统设计与开发」。具体材料以回复为准。

## 项目简介

本系统是一个基于Web的玩具商城系统，采用前后端分离架构（后端Spring Boot + MyBatis，前端Vue3 + Element Plus，数据库MySQL），实现玩具商品的在线浏览、购买、管理等功能。系统分为用户前台和管理后台两大模块。

后端由 ProductController、ProductReviewController 承载，对应前端页面 1 个。

#### 适用角色

- **普通用户**　浏览商品、购物车管理、下单购物、评价商品、管理个人信息。
- **商家**　管理自己店铺的商品、处理订单、查看销售数据。
- **系统管理员**　管理用户、商家、商品分类、菜单权限、查看数据统计。

#### 核心功能

用户注册（用户名、密码、手机号、邮箱）。

**商品浏览与搜索**

商品分类展示（益智玩具、毛绒玩具、电动玩具、积木拼装、遥控玩具等）。商品列表（分页展示、支持按分类筛选）。商品搜索（关键词、品牌、适用年龄等）。商品详情展示（图片、描述、价格、库存、评价）。

对已购买商品进行评价（文字+评分）。

**个人信息管理**

修改个人信息（昵称、手机号、邮箱）。上传/修改头像（头像同步在右上角显示）。

添加商品（名称、品牌、分类、描述、图片上传、价格、库存、适用年龄等）。

**首页数据统计（5-7个图表，一屏展示）**

- **核心指标卡片**　总销售额、本月订单量、活跃用户数、商品总数。
- **销售占比分析**　饼图展示各品类销售占比。
- **商品人气排行**　柱状图展示商品访问/购买次数排行。
- **玩具属性分析**　雷达图对比不同玩具属性维度。
- **年龄段购买分布**　环形图展示各年龄段购买占比。
- **销售趋势跟踪**　折线图展示近6个月销售额走势。
- **订单状态统计**　柱状图展示各状态订单数量。

隐藏"菜单管理"选项（在菜单管理和分配菜单中）。

- **展示列**　订单编号 / 用户ID / 商家ID / 订单总金额 / 实付金额 / 订单状态（0待付款 1待发货 2已发货 3已完成 4已取消 5退款中 6已退款） / 收货人姓名 / 收货人电话。

- **展示列**　分类名称 / 父分类ID / 分类图标 / 排序号 / 状态（1正常 0禁用） / 创建时间 / 更新时间。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 sys_menu、sys_role、sys_role_menu）建立索引，15 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

**数据库设计（核心表）**

sys_role_menu - 角色菜单关联表。sys_user_role - 用户角色关联表。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![订单状态流转图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-177/10.jpg)

图片来自项目原始截图、项目文档中的界面图。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
