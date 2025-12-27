# 拼图方块 (Jigsaw Block) 使用指南

拼图方块是创建可组合结构的核心。本指南将详细解释如何使用它。

## 获取拼图方块

```
/give @s minecraft:jigsaw
```

## 拼图方块界面

放置拼图方块并右键打开界面：

```
┌────────────────────────────────────────────┐
│            Jigsaw Block                    │
├────────────────────────────────────────────┤
│ Name:        [minecraft:empty           ]  │  ← 此拼图点的标识符
│ Target:      [minecraft:empty           ]  │  ← 要匹配的目标标识符
│ Target Pool: [minecraft:empty           ]  │  ← 下一个模板池
│ Final State: [minecraft:air             ]  │  ← 生成后替换成的方块
│ Joint Type:  [Rollable / Aligned        ]  │  ← 连接旋转方式
│ Levels:      [1-7                       ]  │  ← 预览生成深度
├────────────────────────────────────────────┤
│ [Generate] [Done]                          │
└────────────────────────────────────────────┘
```

## 各字段详解

### 1. Name (名称)
- 此拼图连接点的唯一标识符
- 其他结构通过这个名称来连接到此点
- 格式: `命名空间:名称`，例如 `tatarose_structures_mod:house_entrance`

### 2. Target (目标)
- 要连接到的目标拼图点的名称
- 当生成时，系统会在目标池中寻找 `Name` 等于此 `Target` 的拼图点
- 格式同上

### 3. Target Pool (目标池)
- 下一步要从哪个模板池中选择结构
- 格式: `命名空间:路径`
- 例如: `tatarose_structures_mod:village_example/houses`

### 4. Final State (最终状态)
- 结构生成完成后，拼图方块会被替换成这个方块
- 常用值:
  - `minecraft:air` - 替换为空气
  - `minecraft:structure_void` - 结构空位
  - `minecraft:cobblestone` - 圆石（作为地基）

### 5. Joint Type (连接类型)
- **Rollable**: 可以绕Y轴旋转（适用于水平连接）
- **Aligned**: 保持对齐，不旋转（适用于垂直连接）

## 连接匹配规则

```
结构A的拼图方块           结构B的拼图方块
┌─────────────────┐      ┌─────────────────┐
│ Name: "out"     │      │ Name: "in"      │
│ Target: "in"    │ ←──→ │ Target: "out"   │
│ Pool: "houses"  │      │ Pool: "roads"   │
└─────────────────┘      └─────────────────┘

匹配条件: A.Target == B.Name  且  B.Target == A.Name
```

## 实际示例：村庄中心广场

### 中心广场结构 (center.nbt)

```
      北
      ↑
  ┌───[J1]───┐
  │          │
西[J4]  喷泉  [J2]东
  │          │
  └───[J3]───┘
      ↓
      南

[J1] Name: "tatarose_structures_mod:road_connection"
     Target: "tatarose_structures_mod:road_connection"
     Pool: "tatarose_structures_mod:village_example/roads"
     Final State: "minecraft:air"
     Joint: Rollable
```

### 房屋结构 (house_small.nbt)

```
  ┌─────────┐
  │  房屋    │
  │  内部    │
  └────[J]──┘
       ↓
      门口

[J]  Name: "tatarose_structures_mod:house_entrance"
     Target: "tatarose_structures_mod:road_to_house"
     Pool: "minecraft:empty"  ← 不再继续扩展
     Final State: "minecraft:air"
```

### 道路结构 (road_straight.nbt)

```
     [J1]
      │
  ════╪════  道路
      │
     [J2]

[J1] Name: "tatarose_structures_mod:road_connection"
     Target: "tatarose_structures_mod:road_connection"
     Pool: "tatarose_structures_mod:village_example/roads"

[J2] Name: "tatarose_structures_mod:road_to_house"
     Target: "tatarose_structures_mod:house_entrance"
     Pool: "tatarose_structures_mod:village_example/houses"
```

## 创建步骤

### 步骤 1: 规划连接点

在搭建建筑之前，先规划好：
- 每个建筑有哪些连接点
- 连接点的位置和朝向
- 连接点之间的匹配关系

### 步骤 2: 搭建建筑

1. 在游戏中创建超平坦世界
2. 搭建你的建筑
3. 在需要连接的位置放置拼图方块
4. 配置每个拼图方块的属性

### 步骤 3: 保存结构

1. 放置结构方块，设为"保存"模式
2. 调整边界框包围整个建筑（包括拼图方块）
3. 命名并保存
4. 从存档中复制 .nbt 文件到 mod 的 resources 目录

### 步骤 4: 测试

使用命令测试拼图生成：
```
/place jigsaw tatarose_structures_mod:village_example/start_pool tatarose_structures_mod:road_connection 4
```

参数说明:
- 第一个参数: 起始池
- 第二个参数: 匹配的目标名称
- 第三个参数: 生成深度

## 常见问题

### Q: 结构没有连接上？
检查:
1. Name 和 Target 是否正确匹配
2. 拼图方块的朝向是否正确（箭头指向外部）
3. 模板池中是否包含了该结构

### Q: 结构漂浮在空中？
- 检查 `projection` 设置是否正确
- `rigid` = 保持原位置
- `terrain_matching` = 贴合地形

### Q: 结构之间有间隙？
- 拼图方块需要紧贴建筑边缘
- 两个要连接的结构的拼图方块应该面对面

## 高级技巧

### 1. 使用空元素控制概率

在模板池中添加空元素来控制生成概率：
```json
{
  "weight": 3,
  "element": {
    "element_type": "minecraft:empty_pool_element"
  }
}
```

### 2. 使用处理器进行方块替换

```json
"processors": {
  "rules": [
    {
      "input_predicate": { "block": "minecraft:oak_planks" },
      "location_predicate": { "position": { "max": 2 } },
      "output_state": { "Name": "minecraft:mossy_cobblestone" }
    }
  ]
}
```

### 3. 控制生成深度

structure.json 中的 `size` 参数控制最大递归深度：
- `size: 1` = 只生成起始结构
- `size: 4` = 最多4层递归扩展
- `size: 7` = 最大深度（如村庄）
