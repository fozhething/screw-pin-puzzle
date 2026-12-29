# Screw Pin Puzzle

《Nail》是用 **Cocos Creator 3.8.3** 和 TypeScript 制作的螺丝收纳解谜练习。点击可拆的螺丝，将它们按颜色送入盒子。当前没有对应盒子时，螺丝会占用有限的暂存位。拆除螺丝会改变板件的支撑关系，也会打开新的操作空间。

## 项目实现

- 由关卡预制体生成状态账本，集中处理螺丝、板件、盒子和暂存位的规则。
- 通过控制器事件衔接拆卸、飞行、收满换盒、回填和结算动画。
- 使用静态检查脚本约束脚本依赖方向，并校验关卡预制体的结构和孔位数据。

## 本地运行

1. 在 Cocos Dashboard 中用 **Cocos Creator 3.8.3** 导入仓库根目录。
2. 打开 `assets/Scenes/Home.scene` 后点击预览，从游戏首页进入第一关。
3. 构建浏览器版时选择 **Web Mobile**，将 `Home.scene` 设为启动场景，并把 `Game.scene` 一并纳入构建。

用 Node.js 运行下面的项目检查。

```sh
node tools/check-layers.js
node tools/check-level-data.js
```

可在 [架构说明](ARCHITECTURE.md) 中查看账本写入边界、规则与视图的依赖关系，以及关卡装配顺序。

## 验收结果

从 GitHub 全新克隆后，Web Mobile 构建成功，**33 个脚本的分层检查**和 **10 关预制体的数据校验**通过。竖屏浏览器中从首页开始，验证螺丝入盒和暂存，完成第 1 关的 18 颗螺丝，并从结算页进入第 2 关。
