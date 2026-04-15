# SudokuEvo 项目 Code Wiki

## 目录

1. [项目概述](#项目概述)
2. [项目架构](#项目架构)
3. [核心模块](#核心模块)
4. [关键类与函数](#关键类与函数)
5. [算法原理](#算法原理)
6. [依赖关系](#依赖关系)
7. [项目运行方式](#项目运行方式)
8. [配置与参数](#配置与参数)

---

## 项目概述

### 基本信息

- **项目名称**: SudokuEvo
- **项目类型**: .NET Framework 4.6.2 控制台应用程序
- **主要功能**: 使用组合进化算法求解数独谜题
- **作者**: James McCaffrey
- **参考来源**: [MSDN Magazine](https://msdn.microsoft.com/en-us/magazine/mt788626)

### 项目简介

SudokuEvo 是一个基于进化算法的数独求解器。它采用一种特殊的群体智能方法，通过模拟 worker 和 explorer 两种类型的生物（Organism）来协同搜索最优解，最终求解标准 9x9 数独谜题。

---

## 项目架构

### 整体结构

```
/workspace/
├── SudokuEvo/                    # 主项目目录
│   ├── Properties/
│   │   └── AssemblyInfo.cs       # 程序集信息
│   ├── App.config                # 应用程序配置
│   ├── Organism.cs               # Organism 类定义
│   ├── SudokuEvo.csproj          # 项目文件
│   └── SudokuEvoProgram.cs       # 主程序和算法核心逻辑
├── SudokuEvo.sln                  # 解决方案文件
├── README.md                       # 项目说明
├── .gitattributes
└── .gitignore
```

### 类关系图

```
SudokuEvoProgram (主程序类)
    ↓ 包含 ↓
    - Main()                  : 程序入口
    - Solve()                 : 主控函数
    - SolveEvo()              : 进化算法核心
    - RandomMatrix()          : 生成随机矩阵
    - NeighborMatrix()        : 生成邻接矩阵
    - MergeMatrices()         : 矩阵合并
    - Error()                 : 计算错误值
    - DisplayMatrix()         : 显示矩阵
    - 等辅助函数...

Organism (生物个体类)
    ↓ 属性 ↓
    - type                    : 类型 (0=worker, 1=explorer)
    - matrix                  : 数独矩阵
    - error                   : 错误值
    - age                     : 年龄
```

---

## 核心模块

### 1. SudokuEvoProgram 模块

**文件**: [SudokuEvoProgram.cs](file:///workspace/SudokuEvo/SudokuEvoProgram.cs)

**职责**: 
- 提供程序入口点
- 实现进化算法的核心逻辑
- 管理 worker 和 explorer 群体
- 执行数独矩阵操作和错误计算

### 2. Organism 模块

**文件**: [Organism.cs](file:///workspace/SudokuEvo/Organism.cs)

**职责**:
- 表示群体中的单个个体
- 存储数独候选解及其评估信息
- 区分 worker 和 explorer 两种类型的个体

---

## 关键类与函数

### Organism 类

**定义位置**: [Organism.cs](file:///workspace/SudokuEvo/Organism.cs#L9-L22)

#### 构造函数

```csharp
public Organism(int type, int[][] m, int error, int age)
```

**参数**:
- `type`: 个体类型 (0=worker, 1=explorer)
- `m`: 数独矩阵
- `error`: 错误值
- `age`: 年龄

#### 属性

| 属性名 | 类型 | 说明 |
|--------|------|------|
| type | int | 0=worker, 1=explorer |
| matrix | int[][] | 9x9 数独矩阵 |
| error | int | 当前矩阵的错误值 |
| age | int | 个体年龄，用于 worker 重启机制 |

---

### SudokuEvoProgram 类

#### Main 方法

**定义位置**: [SudokuEvoProgram.cs](file:///workspace/SudokuEvo/SudokuEvoProgram.cs#L9-L68)

**功能**: 程序入口点，定义数独问题并启动求解过程。

#### Solve 方法

**定义位置**: [SudokuEvoProgram.cs](file:///workspace/SudokuEvo/SudokuEvoProgram.cs#L71-L87)

**功能**: 主控函数，多次尝试使用不同随机种子求解。

```csharp
public static int[][] Solve(int[][] problem, int numOrganisms, int maxEpochs, int maxRestarts)
```

**参数**:
- `problem`: 数独问题矩阵 (0 表示空白格)
- `numOrganisms`: 群体规模
- `maxEpochs`: 每次尝试的最大迭代次数
- `maxRestarts`: 最大尝试次数

**返回值**: 找到的最佳解矩阵

#### SolveEvo 方法

**定义位置**: [SudokuEvoProgram.cs](file:///workspace/SudokuEvo/SudokuEvoProgram.cs#L112-L236)

**功能**: 进化算法核心实现。

```csharp
public static int[][] SolveEvo(int[][] problem, int numOrganisms, int maxEpochs)
```

**参数**:
- `problem`: 数独问题矩阵
- `numOrganisms`: 群体规模
- `maxEpochs`: 最大迭代次数

**返回值**: 本次尝试找到的最佳解矩阵

**主要步骤**:
1. 初始化群体 (90% workers, 10% explorers)
2. 迭代执行以下步骤直至找到解或达到最大迭代次数:
   - Worker 个体进行局部搜索
   - Explorer 个体随机探索新解
   - 合并最佳 worker 和最佳 explorer
3. 返回最佳解

#### RandomMatrix 方法

**定义位置**: [SudokuEvoProgram.cs](file:///workspace/SudokuEvo/SudokuEvoProgram.cs#L237-L278)

**功能**: 生成随机的有效候选解矩阵。

```csharp
public static int[][] RandomMatrix(int[][] problem)
```

**特点**: 保证每个 3x3 宫内数字 1-9 不重复。

#### NeighborMatrix 方法

**定义位置**: [SudokuEvoProgram.cs](file:///workspace/SudokuEvo/SudokuEvoProgram.cs#L287-L331)

**功能**: 通过交换一个宫内的两个可交换位置生成邻接矩阵。

```csharp
public static int[][] NeighborMatrix(int[][] problem, int[][] matrix)
```

#### MergeMatrices 方法

**定义位置**: [SudokuEvoProgram.cs](file:///workspace/SudokuEvo/SudokuEvoProgram.cs#L375-L390)

**功能**: 合并两个矩阵，每个宫有 50% 概率从第二个矩阵中获取。

```csharp
public static int[][] MergeMatrices(int[][] m1, int[][] m2)
```

#### Error 方法

**定义位置**: [SudokuEvoProgram.cs](file:///workspace/SudokuEvo/SudokuEvoProgram.cs#L391-L425)

**功能**: 计算矩阵的错误值。

```csharp
public static int Error(int[][] matrix)
```

**错误计算规则**:
- 每行中重复数字的数量
- 每列中重复数字的数量
- 总和即为总错误值 (0 表示完美解)

#### DisplayMatrix 方法

**定义位置**: [SudokuEvoProgram.cs](file:///workspace/SudokuEvo/SudokuEvoProgram.cs#L88-L111)

**功能**: 在控制台中格式化显示数独矩阵。

```csharp
public static void DisplayMatrix(int[][] matrix)
```

---

## 算法原理

### 进化算法设计

SudokuEvo 使用一种特殊的混合进化算法，结合了局部搜索和全局探索两种策略。

### 两种个体类型

1. **Worker (类型 0)** - 占 90%
   - 负责局部优化
   - 通过 `NeighborMatrix()` 进行小步搜索
   - 有重启机制 (年龄 > 1000 时重置)
   - 小概率接受较差解 (0.1%)

2. **Explorer (类型 1)** - 占 10%
   - 负责全局探索
   - 通过 `RandomMatrix()` 生成全新解
   - 避免算法陷入局部最优

### 核心流程

```
1. 初始化群体
   ├─ 生成随机矩阵作为初始解
   └─ 计算每个解的错误值

2. 迭代 (epoch)
   ├─ Worker 处理:
   │  ├─ 生成邻接矩阵
   │  ├─ 评估是否接受
   │  └─ 年龄管理
   │
   ├─ Explorer 处理:
   │  └─ 生成全新随机矩阵
   │
   └─ 合并阶段:
      ├─ 找到最佳 worker
      ├─ 找到最佳 explorer
      ├─ 合并两者
      └─ 替换最差 worker

3. 终止条件
   ├─ 找到 error == 0 的解，或
   └─ 达到最大迭代次数
```

### 矩阵约束维护

算法在生成和修改矩阵时始终保证:
- 原始问题中的固定数字不被改变
- 每个 3x3 宫内数字 1-9 唯一
- 仅在空白格 (原始值为 0) 进行操作

---

## 依赖关系

### 外部依赖

项目基于 .NET Framework 4.6.2，主要依赖以下系统程序集:

| 程序集 | 说明 |
|--------|------|
| System | 核心系统库 |
| System.Core | LINQ 等扩展功能 |
| System.Xml.Linq | XML 处理 |
| System.Data.DataSetExtensions | 数据集扩展 |
| Microsoft.CSharp | C# 运行时支持 |
| System.Data | 数据访问 |
| System.Net.Http | HTTP 客户端 |
| System.Xml | XML 支持 |

### 内部依赖

```
SudokuEvoProgram.cs
    ↓ 引用 ↓
    Organism.cs (使用 Organism 类)
        ↓ 引用 ↓
        SudokuEvoProgram (使用静态方法 DuplicateMatrix)
```

---

## 项目运行方式

### 环境要求

- .NET Framework 4.6.2 或更高版本
- Visual Studio 2017 或更高版本 (推荐)
- 或使用 .NET CLI 工具

### 使用 Visual Studio 构建和运行

1. 打开解决方案文件 `SudokuEvo.sln`
2. 选择配置 (Debug/Release) 和平台 (Any CPU)
3. 按 F5 或点击 "开始调试" 按钮运行

### 使用命令行构建

```bash
# 使用 MSBuild 构建
msbuild SudokuEvo.sln /p:Configuration=Release

# 运行程序
cd SudokuEvo\bin\Release
SudokuEvo.exe
```

### 程序输出

程序运行时会在控制台输出:
1. 原始数独问题
2. 每次尝试的 seed 值
3. 每 1000 代的最佳错误值
4. 找到的最佳解
5. 求解是否成功

---

## 配置与参数

### 默认参数 (Main 方法中)

| 参数名 | 默认值 | 说明 |
|--------|--------|------|
| numOrganisms | 200 | 群体中个体总数 |
| maxEpochs | 5000 | 每次尝试的最大迭代次数 |
| maxRestarts | 20000 | 最大尝试次数 (换不同种子) |
| worker 比例 | 90% | 0.90 |
| explorer 比例 | 10% | 0.10 |
| worker 重启年龄 | 1000 | 无改进后重置 |
| 接受差解概率 | 0.001 | 0.1% |

### 数独问题定义

在 [Main](file:///workspace/SudokuEvo/SudokuEvoProgram.cs#L13-L52) 方法中，数独问题以 9x9 二维数组定义:
- `0` 表示空白格，需要填充
- 1-9 表示固定数字，不可修改

内置了多个示例数独问题，可以通过注释切换使用。

---

*此文档基于 SudokuEvo 项目代码自动生成，最后更新: 2026-04-15*
