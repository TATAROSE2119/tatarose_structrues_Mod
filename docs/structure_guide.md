# Minecraft 结构系统指南

## 文件结构

```
data/你的mod_id/
├── structures/                      # NBT结构文件
│   └── my_house.nbt                 # 在游戏中用结构方块导出
│
├── worldgen/
│   ├── structure/                   # 结构定义
│   │   └── my_house.json
│   │
│   ├── structure_set/               # 结构集合（控制生成频率和位置）
│   │   └── my_houses.json
│   │
│   └── template_pool/               # 模板池（拼图结构用）
│       └── my_house/
│           └── start_pool.json
│
└── tags/worldgen/biome/             # 生物群系标签
    └── has_structure/
        └── my_house.json            # 定义在哪些生物群系生成
```

## 各文件详解

### 1. NBT结构文件 (.nbt)

这是实际的建筑数据，通过游戏内的**结构方块**创建：
1. 给自己创造模式和命令权限
2. 使用命令 `/give @s minecraft:structure_block`
3. 放置结构方块，设置为"保存"模式
4. 调整边界框包围你的建筑
5. 输入结构名称，点击"保存"
6. 文件保存在 `.minecraft/saves/世界名/generated/minecraft/structures/`

### 2. 结构定义 (worldgen/structure/*.json)

```json
{
  "type": "minecraft:jigsaw",           // 结构类型
  "start_pool": "tatarose_structures_mod:my_house/start_pool",  // 起始模板池
  "size": 1,                            // 拼图深度
  "start_height": {                     // 起始高度
    "absolute": -1
  },
  "project_start_to_heightmap": "WORLD_SURFACE_WG",  // 高度图投影
  "max_distance_from_center": 80,       // 最大半径
  "biomes": "#tatarose_structures_mod:has_structure/my_house",  // 生物群系标签
  "step": "surface_structures",         // 生成阶段
  "terrain_adaptation": "beard_thin"    // 地形适应方式
}
```

#### 结构类型 (type) 选项：
- `minecraft:jigsaw` - 拼图结构（最灵活）
- `minecraft:single_pool_element` - 单一结构
- 也可以自定义Java类型

#### 地形适应 (terrain_adaptation) 选项：
- `none` - 不适应地形
- `beard_thin` - 薄层地基
- `beard_box` - 方形地基
- `bury` - 埋入地下

### 3. 结构集合 (worldgen/structure_set/*.json)

控制结构在世界中的分布：

```json
{
  "structures": [
    {
      "structure": "tatarose_structures_mod:my_house",
      "weight": 1                       // 权重（多个结构时使用）
    }
  ],
  "placement": {
    "type": "minecraft:random_spread",  // 分布类型
    "spacing": 32,                      // 结构之间最小间隔（区块）
    "separation": 8,                    // 分离距离
    "salt": 123456789                   // 随机种子盐值（保持唯一）
  }
}
```

#### 分布类型 (placement.type)：
- `minecraft:random_spread` - 随机分布（最常用）
- `minecraft:concentric_rings` - 同心环分布（如要塞）

### 4. 模板池 (worldgen/template_pool/*.json)

定义拼图结构的组件：

```json
{
  "fallback": "minecraft:empty",        // 无法放置时的回退
  "elements": [
    {
      "weight": 1,
      "element": {
        "element_type": "minecraft:single_pool_element",
        "location": "tatarose_structures_mod:my_house",  // NBT文件路径
        "projection": "rigid",          // rigid=固定 或 terrain_matching=贴合地形
        "processors": "minecraft:empty" // 处理器（可选，用于方块替换等）
      }
    }
  ]
}
```

### 5. 生物群系标签 (tags/worldgen/biome/has_structure/*.json)

定义结构可以在哪些生物群系生成：

```json
{
  "values": [
    "minecraft:plains",
    "minecraft:forest",
    "minecraft:sunflower_plains",
    "#minecraft:is_forest"              // 可以引用其他标签
  ]
}
```

## Java代码部分

### 注册自定义结构类型（可选）

如果你需要自定义生成逻辑，需要注册结构类型：

```java
public class ModStructures {

    // 注册结构类型
    public static final StructureType<MyCustomStructure> MY_STRUCTURE_TYPE =
        Registry.register(
            Registries.STRUCTURE_TYPE,
            new Identifier("tatarose_structures_mod", "my_structure"),
            () -> MyCustomStructure.CODEC
        );

    public static void register() {
        // 注册方法在mod初始化时调用
    }
}
```

### 自定义结构类

```java
public class MyCustomStructure extends Structure {

    public static final Codec<MyCustomStructure> CODEC = simpleCodec(MyCustomStructure::new);

    public MyCustomStructure(Config config) {
        super(config);
    }

    @Override
    public Optional<StructurePosition> getStructurePosition(Context context) {
        // 自定义生成位置逻辑
        return getStructurePosition(context, Heightmap.Type.WORLD_SURFACE_WG, collector -> {
            // 添加结构片段
            addPieces(collector, context);
        });
    }

    private void addPieces(StructurePiecesCollector collector, Context context) {
        // 添加你的结构片段
    }

    @Override
    public StructureType<?> getType() {
        return ModStructures.MY_STRUCTURE_TYPE;
    }
}
```

## 快速开始步骤

1. **创建建筑**: 在游戏中搭建你的建筑
2. **导出NBT**: 使用结构方块保存为.nbt文件
3. **复制文件**: 将.nbt文件放入 `resources/data/mod_id/structures/`
4. **创建JSON**: 编写structure、structure_set、template_pool配置
5. **测试**: 运行游戏，使用 `/locate structure mod_id:结构名` 测试

## 常用命令

```
/locate structure tatarose_structures_mod:my_house  # 定位结构
/tp @s x y z                                         # 传送过去
/place structure tatarose_structures_mod:my_house   # 直接放置结构
```
