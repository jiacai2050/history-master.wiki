## 1. Node.js 版本低

具体错误信息见 [ISSUE 2](https://github.com/jiacai2050/chrome-history-stat/issues/2)，需要将`Node.js`升级到`v4.0.0`以及之上版本。

在从低版本升级到4.0.0版本以上，并安装所需依赖后，启动时若遇到以下提示错误信息：
```
Cannot find module '/chrome-history-stat/node_modules/sqlite3/lib/binding/node-v47-darwin-x64/node_sqlite3.node'
```
可能是`npm`和`node-gyp`并没有进行升级，需要进行相应升级：
```
sudo npm install npm -g
sudo npm install node-gyp -g
```

感谢 [PuRonglong](https://github.com/PuRonglong) 提供解决方法。