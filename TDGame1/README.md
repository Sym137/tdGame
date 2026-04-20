# TDGame1 - Tower Defense Game

## 项目简介

TDGame1 是一个基于 Java 开发的塔防游戏（Tower Defense Game），使用 Slick2D 游戏框架构建。玩家需要通过策略性地部署各种防御单位来抵御敌人的进攻。

## 技术栈

- **开发语言**: Java (JavaSE-1.6)
- **游戏框架**: Slick2D
- **图形库**: LWJGL (Lightweight Java Game Library)
- **构建工具**: Eclipse 项目

## 项目结构

```
TDGame1/
├── bin/                    # 编译后的 class 文件
│   ├── mdes/slick/         # Slick 动画系统
│   ├── projecte/td/        # 游戏核心代码
│   └── res/                # 测试资源
├── config/                 # 游戏配置文件
│   ├── perfils/            # 玩家配置文件
│   ├── enemics.cfg         # 敌人属性配置
│   ├── unitats.cfg         # 单位属性配置
│   ├── wave.cfg            # 波次配置
│   ├── recursos.cfg        # 资源路径配置
│   ├── opcions.cfg         # 游戏选项配置
│   └── td.cfg              # 主配置文件
├── data/                   # 游戏资源文件
│   ├── font/               # 字体文件
│   ├── image/              # 图片资源
│   │   ├── bo/             # 友方单位图片
│   │   ├── dolent/         # 敌方单位图片
│   │   ├── gui/            # 界面图片
│   │   ├── projectil/      # 投射物图片
│   │   └── morts/          # 死亡动画图片
│   └── sons/               # 音效文件
├── libs/                   # 依赖库
│   ├── slick.jar
│   ├── lwjgl.jar
│   └── slick-util.jar
├── src/                    # 源代码目录
├── .classpath              # Eclipse 类路径配置
├── .project                # Eclipse 项目配置
└── TDGame.iml              # IntelliJ IDEA 模块配置
```

## 核心包结构

| 包名 | 描述 |
|------|------|
| `mdes.slick.animation` | 动画系统，包含缓动函数、时间线等 |
| `projecte.td.componentGUI` | GUI 组件，如菜单按钮、选择器等 |
| `projecte.td.componentIngame` | 游戏内组件，如游戏内菜单 |
| `projecte.td.domini` | 游戏域模型，包含所有游戏实体 |
| `projecte.td.estats` | 游戏状态管理（菜单、游戏中、胜利、失败等） |
| `projecte.td.factories` | 工厂类，用于创建敌人单位 |
| `projecte.td.fx` | 视觉特效 |
| `projecte.td.joc` | 游戏主类和核心逻辑 |
| `projecte.td.managers` | 各种管理器（碰撞、敌人、资源等） |
| `projecte.td.utilitats` | 工具类（配置、音乐播放器等） |

## 游戏特色

### 友方单位

| 单位 | 描述 |
|------|------|
| Miner (矿工) | 产生金币的资源单位 |
| Pistoler (枪手) | 基础远程攻击单位 |
| Escopeta (霰弹枪) | 近距离高伤害单位 |
| MetralletaLleugera (轻机枪) | 中等射速攻击单位 |
| Escut (盾牌) | 防御单位 |
| Bomba (炸弹) | 爆炸伤害单位 |
| Mina (地雷) | 陷阱单位 |
| Motorista (摩托车手) | 高速移动单位 |
| BombaAerea (空投炸弹) | 空中支援单位 |
| Foc (火焰) | 火焰喷射单位 |
| Caixa (箱子) | 高生命值单位 |
| MagRapidesa (速度法师) | 提供速度光环 |
| MagVida (生命法师) | 提供生命光环 |
| Aigua (水) | 特殊单位 |

### 敌方单位

| 敌人 | 描述 |
|------|------|
| Momia (木乃伊) | 基础敌人 |
| Natiu (土著) | 快速近战敌人 |
| Ufo (外星人) | 飞行敌人 |
| Robot (机器人) | 高生命值敌人 |
| Espasa (剑士) | 近战敌人 |
| Cuc (蠕虫) | 慢速高伤害敌人 |
| Cranc (螃蟹) | 高生命值敌人 |
| Insecte (昆虫) | 快速飞行敌人 |
| Zombie (僵尸) | 高伤害敌人 |
| Gos (狗) | 隐形敌人 |
| Yeti (雪人) | Boss 级敌人 |
| BolaNeu (雪球) | 特殊敌人 |

### 游戏机制

- **波次系统**: 共 13 个波次，难度逐渐增加
- **光环系统**: 速度光环和生命光环可增强友方单位
- **资源管理**: 通过矿工产生金币，用于部署单位
- **多存档支持**: 支持 3 个玩家存档

## 配置文件说明

### unitats.cfg
定义友方单位的属性，包括：
- 生命值 (vida)
- 攻击间隔 (cadencia)
- 动画资源 (animation)
- 投射物属性 (projectil)
- 伤害值 (dany)

### enemics.cfg
定义敌方单位的属性，包括：
- 生命值 (vida)
- 移动速度 (velocitat)
- 攻击力 (atac/dany)
- 动画资源 (animation)

### wave.cfg
定义波次配置，包括：
- 可用单位 (unitatsDisponibles)
- 敌人组成 (enemicsWave)
- 时间限制 (temps)
- 新解锁单位 (unitatNova)

## 运行要求

- Java Runtime Environment (JRE) 1.6 或更高版本
- 支持 OpenGL 的显卡

## 如何运行

1. 确保已安装 Java 运行环境
2. 导入项目到 Eclipse 或 IntelliJ IDEA
3. 配置 LWJGL 本地库路径
4. 运行 `projecte.td.joc.Run` 类

## 游戏状态

游戏包含多个状态：
- **EstatIntro**: 游戏介绍
- **EstatLoading**: 加载界面
- **EstatMenuPrincipal**: 主菜单
- **EstatPerfil**: 玩家选择
- **EstatInGame**: 游戏进行中
- **EstatSeguentWave**: 波次准备
- **EstatGuanya**: 胜利界面
- **EstatPerd**: 失败界面
- **EstatDades**: 数据统计
- **EstatMusica**: 音乐设置

## 开发说明

本项目使用 Slick2D 框架开发，Slick2D 是一个基于 LWJGL 的 2D 游戏开发库，提供了：
- 精灵渲染
- 动画系统
- 声音播放
- 输入处理
- 状态管理

## 版本信息

- 版本: 1.0b
- 配置文件版本: td.cfg

## 许可证

本项目仅供学习和研究使用。
