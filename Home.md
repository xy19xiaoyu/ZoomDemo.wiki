#扩展模块自动加载功能介绍
---
## 1.项目添加引用：DzSoft.Extends.AutoSetup.dll
## 2.主窗体添加如下代码
###如果项目有菜单
- 添加一个菜单项"扩展项配置"
- Form_Load添加如下代码

    	private void FormMain_Load(object sender, EventArgs e)
    	{
    		AutomaticLoadingFunction.ErgodicFolderToJsonExtends(tsmExtends)；
    	}

###如果项目没有菜单
- Form_Load添加如下代码

    	private void FormMain_Load(object sender, EventArgs e)
    	{
    		AutomaticLoadingFunction.ErgodicFolderToJsonExtends(null)；
    	}
## 3.扩展模块规范 以AmmeterServices 为例
### 创建 Extends\AmmeterServices\config.json 文件 

    {
    	"AssemblyName": {
    		"FileName": "AmmeterServices", //DLL名称
    		"NameSpace": "DZSOFT.Actions.Extends", //命名空间
    		"ClassName": "AmmeterServices" //类名，如果是不单例模式，可以反射调用
    	},
    	"ConfigForm": { //自动创建菜单,如果扩展功能有配置界面 此节点可控
    		"MenuName":"电流表配置", //菜单
    		"NameSpace": "DZSOFT.Actions.Extends.AmmeterServices", //配置界面命名空间
    		"ClassName": "FrmConfig" //配置界面类名
    	}
    }