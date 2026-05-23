---
name: nexus-visual-story
description: 生成可视化故事卡片，支持多种社交媒体平台格式。使用场景：当用户需要为社交媒体创建视觉内容、制作信息图、生成故事卡片、创建小红书/Instagram/Facebook/Twitter 图片时触发。支持自动布局、智能配色、多平台适配、批量生成。
version: 1.0.0
category: content-creation
dependencies:
  - "@nexus/image-gen>=1.2.0"
  - "@nexus/layout-engine>=2.0.0"
  - "@nexus/color-palette>=1.1.0"
compatibility:
  - "claude-desktop>=2.0.0"
  - "cursor-agent>=1.5.0"
  - "vscode-copilot>=1.0.0"
metadata:
  homepage: https://nexus-skills.dev/visual-story
  author: "Nexus Team"
  license: "MIT"
  tags: ["visual", "social-media", "content", "design", "infographic"]
performance:
  average_execution_time: "15s"
  memory_usage: "256MB"
  cache_enabled: true
  parallel_support: true
---

# Nexus Visual Story - 可视化故事生成器

## 概述

Nexus Visual Story 是一个现代化的可视化故事生成器，专为社交媒体内容创作设计。它结合了 AI 生成、智能布局和设计系统，能够快速生成高质量的视觉内容。

## 核心特性

### 1. 多平台支持
- **小红书**：竖版图片，适合移动端阅读
- **Instagram**：方形/竖版图片，支持故事和帖子
- **Twitter/X**：横版图片，适合信息流
- **Facebook**：多种比例，支持页面和群组
- **LinkedIn**：专业风格，适合商业内容
- **TikTok**：视频封面，适合短视频平台

### 2. 智能布局系统
- **自动布局**：根据内容自动选择最佳布局
- **响应式设计**：适配不同屏幕尺寸
- **内容优先**：确保关键信息突出显示
- **视觉层次**：建立清晰的视觉层次结构

### 3. 设计系统
- **配色方案**：智能配色，支持品牌色
- **字体系统**：多字体支持，确保可读性
- **图标库**：丰富的图标资源
- **动画效果**：支持微交互动画

### 4. AI 增强功能
- **内容分析**：自动分析文本内容
- **图像生成**：AI 生成相关图像
- **风格迁移**：应用特定艺术风格
- **质量优化**：自动优化图像质量

## 快速开始

### 基本使用
```bash
# 生成小红书图片
nexus visual-story "今日星座运势：白羊座今日财运亨通..." --platform=xiaohongshu

# 生成 Instagram 图片
nexus visual-story "5个提高工作效率的技巧" --platform=instagram --style=minimal

# 批量生成
nexus visual-story --input=articles/*.md --output=images/ --platform=all
```

### 在 AI Agent 中使用
```markdown
用户：帮我把这篇文章做成小红书图片
Agent：使用 nexus-visual-story 技能
```

## 设计系统

### 配色系统
```yaml
# 配色方案
palettes:
  warm:
    primary: "#FF6B6B"
    secondary: "#FFD166"
    accent: "#06D6A0"
    background: "#FFFCF9"
    text: "#333333"
    
  cool:
    primary: "#118AB2"
    secondary: "#EF476F"
    accent: "#FFD166"
    background: "#F8F9FA"
    text: "#212529"
    
  dark:
    primary: "#7209B7"
    secondary: "#3A86FF"
    accent: "#FF006E"
    background: "#121212"
    text: "#FFFFFF"
    
  brand:
    # 支持自定义品牌色
    primary: "#{brand_color}"
    secondary: "#{secondary_color}"
    accent: "#{accent_color}"
    background: "#FFFFFF"
    text: "#000000"
```

### 字体系统
```yaml
# 字体配置
fonts:
  chinese:
    title: "PingFang SC, Microsoft YaHei, sans-serif"
    body: "PingFang SC, Microsoft YaHei, sans-serif"
    accent: "PingFang SC, Microsoft YaHei, sans-serif"
    
  english:
    title: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    body: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    accent: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    
  sizes:
    title: "24px"
    subtitle: "18px"
    body: "16px"
    caption: "14px"
    small: "12px"
```

### 布局系统
```yaml
# 布局模板
layouts:
  hero:
    structure: "title + image + text + call-to-action"
    ratio: "9:16"
    best_for: "封面图、重要公告"
    
  list:
    structure: "title + list-items + summary"
    ratio: "1:1"
    best_for: "清单、步骤、技巧"
    
  comparison:
    structure: "title + side-by-side + conclusion"
    ratio: "16:9"
    best_for: "对比、优缺点分析"
    
  timeline:
    structure: "title + timeline + milestones"
    ratio: "9:16"
    best_for: "时间线、发展历程"
    
  infographic:
    structure: "title + data-visualization + insights"
    ratio: "1:1.414"  # A4比例
    best_for: "数据可视化、信息图"
```

## 工作流程

### 1. 内容分析
```python
# 内容分析器
class ContentAnalyzer:
    def analyze(self, text):
        # 1. 提取关键信息
        keywords = extract_keywords(text)
        
        # 2. 确定内容类型
        content_type = classify_content(text)
        
        # 3. 提取结构化数据
        structure = extract_structure(text)
        
        # 4. 生成摘要
        summary = generate_summary(text)
        
        return {
            "keywords": keywords,
            "type": content_type,
            "structure": structure,
            "summary": summary
        }
```

### 2. 布局规划
```python
# 布局规划器
class LayoutPlanner:
    def plan(self, content_analysis, platform, style):
        # 1. 选择布局模板
        layout = self.select_layout(content_analysis, platform)
        
        # 2. 分配内容区域
        regions = self.allocate_regions(layout, content_analysis)
        
        # 3. 确定视觉层次
        hierarchy = self.create_hierarchy(regions)
        
        # 4. 生成布局规范
        spec = self.generate_spec(layout, regions, hierarchy, style)
        
        return spec
```

### 3. 设计生成
```python
# 设计生成器
class DesignGenerator:
    def generate(self, layout_spec):
        # 1. 应用配色方案
        colors = self.apply_color_palette(layout_spec)
        
        # 2. 设置字体系统
        typography = self.set_typography(layout_spec)
        
        # 3. 添加视觉元素
        elements = self.add_visual_elements(layout_spec)
        
        # 4. 生成设计稿
        design = self.render_design(colors, typography, elements)
        
        return design
```

### 4. 图像生成
```python
# 图像生成器
class ImageGenerator:
    def generate(self, design, platform):
        # 1. 转换为平台特定格式
        format = self.get_platform_format(platform)
        
        # 2. 优化图像质量
        optimized = self.optimize_image(design, format)
        
        # 3. 添加元数据
        with_metadata = self.add_metadata(optimized, platform)
        
        # 4. 输出最终图像
        output = self.export_image(with_metadata, format)
        
        return output
```

## 配置选项

### 命令行选项
```bash
# 基本选项
--platform <name>        # 目标平台
--style <name>          # 视觉风格
--layout <name>         # 布局模板
--palette <name>        # 配色方案

# 输出选项
--output <path>         # 输出目录
--format <format>       # 输出格式 (png, jpg, webp)
--quality <number>      # 图像质量 (1-100)

# 高级选项
--batch-size <number>   # 批量处理数量
--parallel <number>     # 并行处理数量
--cache <true/false>    # 启用缓存
--debug <true/false>    # 调试模式
```

### 配置文件
```yaml
# config.yaml
nexus:
  visual-story:
    # 默认配置
    default_platform: "xiaohongshu"
    default_style: "modern"
    default_palette: "warm"
    
    # 输出配置
    output:
      directory: "./output"
      format: "png"
      quality: 90
      naming: "{timestamp}-{platform}-{slug}"
    
    # 性能配置
    performance:
      cache_enabled: true
      cache_ttl: 3600  # 1小时
      max_parallel: 5
      timeout: 30000   # 30秒
      
    # 平台特定配置
    platforms:
      xiaohongshu:
        ratio: "3:4"
        max_width: 1080
        max_height: 1440
        watermark: true
        
      instagram:
        ratio: "1:1"
        max_width: 1080
        max_height: 1080
        watermark: false
        
      twitter:
        ratio: "16:9"
        max_width: 1200
        max_height: 675
        watermark: false
```

## 使用示例

### 示例 1：生成小红书图片
```bash
nexus visual-story \
  --input="content/article.md" \
  --platform=xiaohongshu \
  --style=fresh \
  --palette=macaron \
  --output="./images/xhs" \
  --format=webp \
  --quality=85 \
  --batch-size=10
```

### 示例 2：生成多平台内容
```bash
nexus visual-story \
  --input="content/product-launch.md" \
  --platform=all \
  --style=corporate \
  --palette=brand \
  --brand-color="#007AFF" \
  --output="./campaign" \
  --parallel=3 \
  --cache=true
```

### 示例 3：API 调用
```python
import nexus_visual_story

# 初始化客户端
client = nexus_visual_story.Client(api_key="your-api-key")

# 生成图片
result = client.generate(
    content="5个提高工作效率的技巧...",
    platform="instagram",
    style="minimal",
    palette="cool"
)

# 保存结果
result.save("./output/image.png")
print(f"生成成功: {result.url}")
```

## 性能优化

### 缓存策略
```typescript
interface CacheStrategy {
  // 内存缓存（快速访问）
  memory: {
    enabled: boolean;
    maxSize: number;
    ttl: number;
  };
  
  // 磁盘缓存（持久化）
  disk: {
    enabled: boolean;
    directory: string;
    compression: boolean;
  };
  
  // CDN 缓存（分布式）
  cdn: {
    enabled: boolean;
    provider: "cloudflare" | "akamai" | "custom";
    ttl: number;
  };
}
```

### 并行处理
```python
class ParallelProcessor:
    def process_batch(self, tasks, max_workers=5):
        with ThreadPoolExecutor(max_workers=max_workers) as executor:
            # 提交任务
            futures = [executor.submit(self.process_task, task) for task in tasks]
            
            # 收集结果
            results = []
            for future in as_completed(futures):
                try:
                    result = future.result()
                    results.append(result)
                except Exception as e:
                    logger.error(f"任务失败: {e}")
                    
            return results
```

### 懒加载
```typescript
class LazyResourceLoader {
  private resources = new Map<string, Promise<any>>();
  
  async load(resourceName: string): Promise<any> {
    if (!this.resources.has(resourceName)) {
      this.resources.set(resourceName, this.loadResource(resourceName));
    }
    return this.resources.get(resourceName)!;
  }
  
  private async loadResource(name: string): Promise<any> {
    // 按需加载资源
    const config = await this.loadConfig(name);
    const data = await this.fetchData(config.url);
    return this.processData(data);
  }
}
```

## 错误处理

### 错误类型
```yaml
errors:
  validation:
    - code: "INVALID_INPUT"
      message: "输入内容无效"
      solution: "请检查输入内容格式"
      
    - code: "UNSUPPORTED_PLATFORM"
      message: "不支持的平台"
      solution: "请使用支持的平台名称"
      
  generation:
    - code: "GENERATION_FAILED"
      message: "图像生成失败"
      solution: "请重试或调整参数"
      
    - code: "TIMEOUT"
      message: "生成超时"
      solution: "请减少内容长度或调整超时设置"
      
  system:
    - code: "OUT_OF_MEMORY"
      message: "内存不足"
      solution: "请减少批量处理数量"
      
    - code: "DISK_FULL"
      message: "磁盘空间不足"
      solution: "请清理磁盘空间"
```

### 重试机制
```python
class RetryManager:
    def __init__(self, max_retries=3, backoff_factor=2):
        self.max_retries = max_retries
        self.backoff_factor = backoff_factor
        
    async def execute_with_retry(self, func, *args, **kwargs):
        for attempt in range(self.max_retries):
            try:
                return await func(*args, **kwargs)
            except RetryableError as e:
                if attempt == self.max_retries - 1:
                    raise
                    
                # 指数退避
                delay = self.backoff_factor ** attempt
                await asyncio.sleep(delay)
                
        raise MaxRetriesExceeded()
```

## 监控和日志

### 监控指标
```yaml
metrics:
  performance:
    - name: "generation_time"
      type: "histogram"
      unit: "milliseconds"
      labels: ["platform", "style"]
      
    - name: "success_rate"
      type: "gauge"
      unit: "percent"
      labels: ["platform"]
      
    - name: "cache_hit_rate"
      type: "gauge"
      unit: "percent"
      
  business:
    - name: "images_generated"
      type: "counter"
      labels: ["platform", "style"]
      
    - name: "user_satisfaction"
      type: "gauge"
      unit: "score"
```

### 日志配置
```yaml
logging:
  level: "INFO"
  format: "json"
  outputs:
    - type: "file"
      path: "./logs/nexus-visual-story.log"
      rotation: "daily"
      retention: "30d"
      
    - type: "console"
      enabled: true
      
    - type: "elasticsearch"
      enabled: false
      url: "http://localhost:9200"
      index: "nexus-logs"
```

## 扩展和自定义

### 自定义模板
```yaml
# custom-template.yaml
template:
  name: "my-brand-template"
  version: "1.0.0"
  
  layout:
    structure: "custom"
    regions:
      header:
        height: "100px"
        background: "#FFFFFF"
        
      content:
        height: "auto"
        padding: "20px"
        
      footer:
        height: "50px"
        background: "#F5F5F5"
        
  style:
    colors:
      primary: "#{brand_primary}"
      secondary: "#{brand_secondary}"
      accent: "#{brand_accent}"
      
    fonts:
      title: "CustomFont, sans-serif"
      body: "CustomFont, sans-serif"
      
  elements:
    logo:
      path: "./assets/logo.png"
      position: "top-left"
      size: "40px"
      
    watermark:
      enabled: true
      text: "© My Brand"
      opacity: 0.3
```

### 插件系统
```typescript
interface VisualStoryPlugin {
  name: string;
  version: string;
  
  // 生命周期钩子
  onContentAnalysis?(content: any): Promise<any>;
  onLayoutPlanning?(layout: any): Promise<any>;
  onDesignGeneration?(design: any): Promise<any>;
  onImageGeneration?(image: any): Promise<any>;
  
  // 自定义处理器
  processors?: {
    [key: string]: (input: any) => Promise<any>;
  };
}

// 注册插件
visualStory.registerPlugin({
  name: "seo-optimizer",
  version: "1.0.0",
  
  onImageGeneration: async (image) => {
    // 添加 SEO 优化
    image.metadata = {
      ...image.metadata,
      alt: generateAltText(image),
      title: generateImageTitle(image)
    };
    return image;
  }
});
```

## 最佳实践

### 1. 内容准备
```markdown
# 最佳实践：内容结构
- 标题：简洁明了，吸引眼球
- 正文：分段清晰，重点突出
- 要点：使用列表或图标
- 总结：简短有力，有行动号召

# 避免的问题
- 文字过多，影响可读性
- 信息杂乱，没有重点
- 格式不一致，影响美观
```

### 2. 平台适配
```yaml
# 平台最佳实践
platforms:
  xiaohongshu:
    - 使用竖版图片
    - 文字简洁，重点突出
    - 配色柔和，适合女性用户
    - 添加相关标签
    
  instagram:
    - 高质量图片
    - 简洁的文案
    - 使用相关话题标签
    - 考虑故事和帖子不同格式
    
  twitter:
    - 信息密度高
    - 快速传达核心信息
    - 适合信息图和数据可视化
    - 添加 alt 文本
```

### 3. 性能优化
```bash
# 批量处理
nexus visual-story --input=articles/*.md --batch-size=20 --parallel=5

# 启用缓存
nexus visual-story --cache=true --cache-ttl=3600

# 使用 CDN
nexus visual-story --cdn=true --cdn-provider=cloudflare
```

## 故障排除

### 常见问题
```markdown
## 问题：生成时间过长
**原因**：内容过长或图像复杂
**解决方案**：
1. 减少内容长度
2. 使用更简单的样式
3. 启用缓存
4. 增加超时时间

## 问题：图像质量差
**原因**：压缩过度或分辨率低
**解决方案**：
1. 提高质量设置 (--quality=90)
2. 使用无损格式 (--format=png)
3. 增加图像尺寸

## 问题：内存不足
**原因**：批量处理数量过多
**解决方案**：
1. 减少批量大小 (--batch-size=5)
2. 增加系统内存
3. 使用流式处理
```

### 调试模式
```bash
# 启用调试模式
nexus visual-story --debug=true --verbose

# 查看详细日志
tail -f logs/nexus-visual-story.log

# 性能分析
nexus visual-story --profile=true --output-profile=profile.json
```

## 更新日志

### v1.0.0 (2024-01-01)
- 初始版本发布
- 支持 6 个主要社交平台
- 内置 10 种设计风格
- 智能布局系统
- 批量处理功能

### v1.1.0 (计划中)
- 支持更多平台
- 增强 AI 生成能力
- 实时协作功能
- 性能优化

## 支持和贡献

### 获取帮助
- **文档**：https://nexus-skills.dev/docs/visual-story
- **社区**：https://community.nexus-skills.dev
- **GitHub**：https://github.com/nexus-skills/visual-story
- **邮件**：support@nexus-skills.dev

### 贡献指南
1. Fork 仓库
2. 创建功能分支
3. 提交更改
4. 创建 Pull Request
5. 通过代码审查

### 行为准则
请遵守我们的行为准则，确保社区友好和包容。

---

**Nexus Visual Story** - 让视觉内容创作变得简单而强大